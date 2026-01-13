# system design for selling products
This project is a system design for a commercial product selling platform.
The service exposes REST APIs that allow users to view, order, and pay for products.

## Sequence Flows
1. View Products: 
- Users can browse and view product details
- Diagram: view-product.puml
2. Reserve Order:
- Users can reserve products to prevent overselling
- Diagram: reserve-order-product.puml
3. Payment:
- Users can pay for reserved products
- Diagram: payment.puml

## Technologies
Backend: Spring WebFlux / Netty + Java (non-blocking to handle 3000 concurrent requests per pod)
Caching: Redis (cache + distributed lock)
Message Queue: Kafka (event-driven async processing) (persistent)
Database: PostgreSQL/Oracle
Connection Pool: HikariCP (prevent redundant DB connections)
Deployment & Scaling: Kubernetes

## Architecture & Deployment
- Database: 2 server, 1 cluster for products & orders, 1 cluster for payments
- Kafka: 1 server
- Redis: 1 server for Cache and distributed lock
- Backend services: 2 servers, Each VM runs OrderService, ProductService, PaymentService, Gateway
  - VM1: OrderService pod 1, ProductService pod 1, PaymentService pod 1, Gateway pod 1
  - VM2: OrderService pod 2, ProductService pod 2, PaymentService pod 2, Gateway pod 2
Backend is deployed on different VMs to avoid single point of failure.

## System Requirement
1. Low latency:
- Redis caching of product information to reduce DB load and improve response time.
2. Data consistency:
- Distributed lock via Redis prevents overselling.
- Fencing tokens ensure safe payment handling.
3. Asynchronous processing:
- Kafka used to decouple order creation and payment processing.
- Users are not blocked while events propagate to PaymentService.
4. Database write optimization:
- Almost write-only DB design.
- HikariCP connection pool to reduce DB connection overhead.
5. Load balancing:
- Using gateway to load balancing

## Flow Summary
1. View products
- Cached in Redis
- Low latency reads
2. Order products
- Acquire Redis distributed lock -> check stock -> reserve in Redis
- Release lock
3. Payment
- Check fencing token -> return mobile payment processing
- Push kafka Payment Pending Event
- Update Batch Payment and Batch Order status PENDING 
- Call Payment Gateway
- On success -> mark payment SUCCESS -> push event to Kafka -> converts HOLD -> SOLD -> update status SUCCESS
- On failure -> mark payment FAILED -> push event to Kafka -> remove HOLD / release stock in Redis -> update status FAILED
- Batch update Payment SUCCESS/FAILED

## High Availability
1. For 6000 concurrent requests view product:
- Product info is cached in Redis
- Using redis cache to reduce latency and database hits
- Redis can handle 50k–100k ops/sec for single instances
- Database layer: can handle 600 concurrent connection (300 connections x 2 server) -> hit DB
only not found in cache
- Backend: 2 servers non-blocking Spring WebFlux / Netty → can handle 6000 of concurrent requests with low latency
-> Can handle 6000 concurrent requests
-> Low latency because request get from redis cache
2. For 6000 concurrent requests buy product:
- User must view products to buy product -> acquire Redis distributed lock
- When user purchase product, the transaction is processing and all process payment is process in background
- Update database with batch_size=200 or time_out = 100ms
- Update batch_size=200: 
  - Order: 12000 /s
  - Payment: 12000 /s
  - Conditional Database < 100 commit/s -> batch_size = 200 -> estimate 60 commit/s if batch_size is large -> latency + memory
-> Can handle 6000 concurrent requests
-> Low latency because return response processing to FE and async processing
-> Using distributed lock to prevent the number of successful purchased items is more than the number of available items in stock
- No single point of failure:
  - Redis: if redis down -> stop buy -> prevent lost money/data
  - Kafka: if order-service or payment-service down -> events are persisted in Kafka, services resume processing after restart
  - Backend: if 1 pod is down -> routes traffic to another pod
  - Database: if database down -> offset kafka not commit -> retry + dead letter queue
## Scaling
Horizontal Scaling:
- Redis: Redis Sentinel for failover
- Kafka: Add brokers + partitions
- DB: replica for Product to scale readable, sharding order and payment
- Backend: add more pods to increase capacity

## Improvement
- Add audit log to trace user action (with elasticsearch)
- Add authentication service (using keycloak)
- Add Authorization service to check user permission (RBAC)
- Add notification service to notify user about order status (Firebase)
