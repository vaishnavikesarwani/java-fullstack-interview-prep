# Microservices

## Checklist
- [ ] Monolith vs microservices trade-offs, bounded contexts (DDD basics)
- [ ] API Gateway (Spring Cloud Gateway), service discovery (Eureka/Consul/Kubernetes DNS)
- [ ] Config management (Spring Cloud Config, AWS Parameter Store/Secrets Manager)
- [ ] Inter-service communication: REST (`WebClient`/`RestClient`), OpenFeign, gRPC basics
- [ ] Messaging: Kafka (topics, partitions, consumer groups, offsets, idempotency), RabbitMQ basics
- [ ] Resilience4j: circuit breaker, retry, rate limiter, bulkhead, timeout
- [ ] Data patterns: database per service, Saga (choreography vs orchestration), Outbox, CQRS, event sourcing basics
- [ ] Distributed tracing (Micrometer Tracing/OpenTelemetry), centralized logging, correlation IDs
- [ ] Contract testing (Pact), API versioning
- [ ] Containerization: Docker, Kubernetes basics (pod, deployment, service, ingress, probes)

## Common interview questions
1. When would you not use microservices?
2. How do you split a monolith? What is a bounded context?
3. How do you maintain data consistency without distributed transactions?
4. Explain the Saga pattern with an order/payment/inventory example.
5. What is the Outbox pattern and what problem does it solve?
6. How does the circuit breaker work? Explain its states.
7. How do you make a Kafka consumer idempotent? What are delivery guarantees?
8. How do you handle ordering in Kafka?
9. How do services discover each other?
10. How do you trace one request across 5 services?
11. How do you version APIs without breaking clients?
12. Sync vs async communication: how do you choose?
13. How do you deploy with zero downtime (rolling, blue/green, canary)?
14. How do you handle a failing downstream service?
15. How do you secure service-to-service calls?

## Hands-on
- Build `order-service` and `inventory-service` with a gateway.
- Publish an `OrderCreated` event to Kafka, consume it in inventory, and implement a compensating action.
- Add Resilience4j and simulate failures to show fallbacks.
- Run it all with Docker Compose.
