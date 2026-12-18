# Capstone Project: Mini E-Commerce

One project that touches every topic, so you can demo and discuss it in interviews.

## Scope
- **Frontend (React + TypeScript):** login/register, product list with search and pagination, cart, checkout, order history, admin product management.
- **Backend (Spring Boot 3, Java 21):**
  - `auth-service`: JWT/OAuth2, roles
  - `product-service`: catalog, Postgres, Redis cache
  - `order-service`: orders, publishes `OrderCreated` to Kafka
  - `inventory-service`: consumes events, updates stock
  - `api-gateway`: routing, token validation, rate limiting
- **AI feature:** "Ask about products" using RAG over the product catalog, plus an MCP server exposing `search_products` and `get_order_status` tools.
- **DevOps:** Dockerfiles, Docker Compose, GitHub Actions, AWS ECS Fargate + RDS + S3/CloudFront, CloudWatch alarms.

## Milestones
- [ ] 1. Product service + tests
- [ ] 2. Auth service with JWT and roles
- [ ] 3. Order and inventory services with Kafka and Saga-style compensation
- [ ] 4. Gateway + Resilience4j
- [ ] 5. React UI wired to the gateway
- [ ] 6. Dockerize everything and run via Compose
- [ ] 7. CI/CD and deploy to AWS
- [ ] 8. Add the AI/RAG and MCP features
- [ ] 9. Write a README with an architecture diagram and a demo GIF

## Be ready to explain
- Why you chose these service boundaries.
- How you handle failures and data consistency.
- How auth flows from React to the services.
- Cost, scaling, and what you would improve next.
