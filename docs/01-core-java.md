# Core Java

## Checklist
- [ ] OOP, SOLID, immutability, `equals`/`hashCode` contract
- [ ] Collections internals: `HashMap` (buckets, treeification, resize), `ConcurrentHashMap`, `ArrayList` vs `LinkedList`, `TreeMap`, `PriorityQueue`
- [ ] Generics, wildcards, type erasure
- [ ] Exceptions: checked vs unchecked, try-with-resources
- [ ] Java 8: lambdas, functional interfaces, Streams, `Optional`, `CompletableFuture`
- [ ] Java 9 to 21: records, sealed classes, pattern matching, text blocks, virtual threads
- [ ] Concurrency: threads, `ExecutorService`, `synchronized`, `volatile`, locks, atomic classes, Java Memory Model, deadlock
- [ ] JVM: heap/stack/metaspace, GC (G1, ZGC), class loading, memory leaks, tuning flags
- [ ] Design patterns: Singleton, Factory, Builder, Strategy, Observer, Decorator

## Common interview questions
Tick a question once you can answer it aloud in about 30 seconds. **Progress: 4 / 15**

- [x] 1. How does `HashMap` work internally? What changed in Java 8? _(done 2026-12-20)_
- [x] 2. `HashMap` vs `ConcurrentHashMap` vs `Hashtable`. _(done 2026-12-20)_
- [x] 3. Why must you override `hashCode` when you override `equals`? _(done 2026-12-20)_
- [x] 4. Explain `volatile` vs `synchronized` vs `AtomicInteger`. _(done 2026-12-20)_
- [ ] 5. How do you create a thread-safe singleton?
- [ ] 6. What is a deadlock? How do you detect and prevent it?
- [ ] 7. `ExecutorService` thread pool types and how you size a pool.
- [ ] 8. `CompletableFuture`: `thenApply` vs `thenCompose` vs `thenCombine`.
- [ ] 9. Stream pitfalls: laziness, `parallelStream`, stateful operations.
- [ ] 10. How does garbage collection work? Compare G1 and ZGC.
- [ ] 11. How would you diagnose an `OutOfMemoryError` in production?
- [ ] 12. Why are strings immutable? What is the string pool?
- [ ] 13. Records vs Lombok `@Value`. When to use sealed classes.
- [ ] 14. What are virtual threads and when do they help?
- [ ] 15. Checked vs unchecked exceptions. How do you design exception handling in a service?

## Hands-on
- Write a thread-safe LRU cache (`LinkedHashMap` and then with locks).
- Build a producer-consumer with `BlockingQueue`.
- Reproduce and fix a deadlock.
- Take a heap dump and find a leak with VisualVM or Eclipse MAT.
