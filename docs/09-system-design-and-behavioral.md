# System Design and Behavioral

## System design approach
1. Clarify functional and non-functional requirements (scale, latency, availability).
2. Estimate load (requests per second, storage).
3. Draw the high-level design: clients, gateway, services, DB, cache, queue.
4. Design the data model and APIs.
5. Deep dive into bottlenecks: caching, sharding, replication, consistency.
6. Discuss failures, monitoring, and trade-offs.

## Topics
- [ ] Load balancing, caching (Redis, CDN), cache invalidation
- [ ] SQL vs NoSQL, indexing, replication, sharding
- [ ] CAP theorem, eventual consistency
- [ ] Message queues and event-driven design
- [ ] Rate limiting, idempotency, pagination
- [ ] Observability: logs, metrics, traces

## Practice designs (write each up in a page)
1. URL shortener
2. Rate limiter
3. Notification service
4. E-commerce order flow (cart, payment, inventory)
5. Chat application
6. Document Q&A service with RAG

## Behavioral (STAR method)
Prepare 6 stories from your 5 years: Situation, Task, Action, Result.
- A production incident you fixed
- A time you disagreed with a teammate or lead
- A project you led or owned end to end
- A performance improvement with numbers
- A failure and what you learned
- Mentoring a junior or improving a process

## Questions to expect
- Walk me through your current project architecture.
- What was the hardest bug you debugged in production?
- Why are you leaving your current company?
- What would you do in the first 90 days?

## Resume tips
- Lead with impact and numbers ("Cut API latency by 40%").
- List the tech stack per project. Add your capstone's GitHub and live link.
