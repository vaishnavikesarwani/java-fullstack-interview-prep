# Spring Boot

## Checklist
- [ ] IoC/DI, bean lifecycle, scopes, `@Configuration`, `@Bean`, constructor injection
- [ ] Auto-configuration, starters, `application.yml`, profiles, `@ConfigurationProperties`
- [ ] REST: `@RestController`, DTOs, validation (`@Valid`), `@ControllerAdvice`, `ProblemDetail`
- [ ] Spring Data JPA: entities, relationships, lazy vs eager, N+1 problem, projections, pagination
- [ ] Transactions: `@Transactional`, propagation, isolation, rollback rules, proxy pitfalls
- [ ] Caching (`@Cacheable`, Redis), scheduling, async
- [ ] Actuator, Micrometer metrics, logging (SLF4J, MDC)
- [ ] Testing: JUnit 5, Mockito, `@WebMvcTest`, `@DataJpaTest`, Testcontainers
- [ ] Flyway/Liquibase migrations
- [ ] OpenAPI/Swagger docs

## Common interview questions
1. What does `@SpringBootApplication` do?
2. How does auto-configuration work?
3. Constructor vs field injection. Why prefer constructor?
4. Bean scopes. How do you inject a prototype bean into a singleton?
5. How does `@Transactional` work? Why does a self-invocation not start a transaction?
6. Propagation `REQUIRED` vs `REQUIRES_NEW`. Isolation levels and the anomalies they prevent.
7. What is the N+1 problem and how do you fix it (`JOIN FETCH`, `@EntityGraph`, batch size)?
8. `LazyInitializationException`: cause and fix.
9. How do you handle global exceptions?
10. How do you configure different environments?
11. `@Component` vs `@Service` vs `@Repository`.
12. How would you improve the performance of a slow endpoint?
13. Optimistic vs pessimistic locking in JPA.
14. How do you secure and monitor Actuator endpoints?
15. How do you write integration tests with a real database?

## Hands-on
- Build a Product/Order CRUD API with Postgres, pagination, validation, and global error handling.
- Add Flyway migrations, Testcontainers tests, and an N+1 example you then fix.
- Expose Actuator metrics and view them in Prometheus/Grafana.
