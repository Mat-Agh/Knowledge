# Coroutines and async boundaries in Spring Boot

**Status:** Active
**Last updated:** 2026-12-01

Rules for safely combining Kotlin coroutines with Spring Boot, JDBC/JPA blocking drivers, and outbound network I/O.

## Core rules

1. **Structured concurrency only (`coroutineScope` / `supervisorScope`):** Never launch fire-and-forget work on `GlobalScope` or an unmanaged `CoroutineScope(Dispatchers.IO)` inside request handlers; child tasks must be bounded by caller lifetime or an explicit injected lifecycle-managed bean.
2. **Keep `@Transactional` synchronous:** Spring's classic JDBC/JPA `PlatformTransactionManager` binds transactions to the current thread (`ThreadLocal`). Do not suspend across dispatcher switches (`withContext(Dispatchers.IO)`) inside a `@Transactional` JDBC method — finish transactional DB writes cleanly, commit, and perform async fan-out or outbound HTTP calls afterward (via outbox or separate coroutine scope).
3. **Always bound outbound calls with `withTimeout`:** Every WebClient / HTTP / RPC suspension call must declare a finite timeout aligned with circuit-breaker budgets; rethrow `CancellationException` directly (never swallow it in `catch (e: Exception)`).
4. **Isolate blocking I/O:** Wrap unavoidable blocking SDK calls on virtual threads or `Dispatchers.IO`, never on Reactor Netty event-loop threads.

## Navigation

- Up: [Spring Boot Kotlin](README.md)
- Related: [persistence.md](persistence.md) · [events-outbox-inbox.md](events-outbox-inbox.md)
