# Rust traits, injection and async

**Status:** Active
**Last updated:** 2027-01-01

## Traits and injection

- Every use case, repository and port is a trait in `domain`, with `Send + Sync`
  supertraits when shared between tasks.
- Consumers hold `Arc<dyn Trait>` received through a constructor. This keeps
  signatures readable; the cost of dynamic dispatch is irrelevant next to I/O.
- Use generics inside a crate, or on a measured hot path.
- Implementations are `pub(crate)`. The layer's `di.rs` is the only place that
  names them.
- Traits are for boundaries. A helper with one implementation inside one module
  stays a function or a struct.

## Async traits

Native `async fn` in traits is stable, but a trait that uses it cannot yet be used
as `dyn Trait`, and a public one cannot add a `Send` bound later
([announcement](https://blog.rust-lang.org/2023/12/21/async-fn-rpit-in-traits/)).
So traits injected as `Arc<dyn Trait>` use
[`async-trait`](https://docs.rs/async-trait). Statically dispatched traits use
native `async fn`. Revisit this when native dynamic dispatch is stable.

## Async rules

- One runtime (Tokio), started by the app. Libraries do not create runtimes.
- Never block a runtime worker: use async drivers, and `spawn_blocking` for
  unavoidable blocking or heavy CPU work.
- Every outbound call has a timeout. Retries are bounded, jittered, and only for
  operations that are safe to repeat.
- Every spawned task has an owner that awaits it (`JoinSet` or a task tracker).
  No fire-and-forget.
- Channels and queues are bounded, so overload is visible.
- A future can be dropped at any `.await`. Keep multi-step writes in one
  transaction or make them safe to resume.
- Do not hold a `std::sync` lock across `.await`. Prefer not sharing mutable state
  at all; give it to one task and send it messages.
- Shut down gracefully: stop accepting, cancel through a token, drain with a
  deadline.

## Transactions

A transaction begins and ends inside one repository method. A change that spans
several tables and must publish an event writes the outbox row in that same method
([outbox and inbox](../kotlin/backend/spring/events-outbox-inbox.md)).

## Navigation

- Up: [Rust](README.md)
- Related: [Architecture](architecture.md) · [Services](services.md)
