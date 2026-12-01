# Thin Android and iOS platform shells

**Status:** Active
**Last updated:** 2026-12-01

How Kotlin Multiplatform clients split responsibilities between shared `commonMain` modules and thin Android / iOS native entrypoints.

## Core boundary rule

1. **Zero duplicated business logic:** Validation, state machines, cryptographic framing, API serialization, and navigation orchestration live in shared Kotlin (`commonMain`), never forked separately in Swift and Android `Activity`/`Fragment` classes.
2. **Thin host shells (`androidApp`, `iosApp`):** Platform entrypoints do only four things:
   - Initialize dependency injection (Koin) with platform driver/storage bindings.
   - Forward OS lifecycle events (foreground/background, deep links, push tokens, notification permissions).
   - Supply `expect`/`actual` OS bridges (Keystore/Keychain, SQLDelight driver, media pickers, biometric prompt).
   - Host the single shared root Compose/UIViewController entry view.
3. **Never bypass `commonMain` repositories:** Native UI wrappers or broadcast receivers that persist state call shared domain use cases or background coordinators so encryption, schema migration, and retry policies remain identical across OSes.
4. **Compile-check both targets when touching `commonMain` or DI:** Changes to shared signatures or DI graphs must keep both Android and iOS bindings green (`android.md` + `ios.md`).

## Navigation

- Up: [KMP & Compose client](README.md)
- Related: [kmp-source-sets.md](kmp-source-sets.md) · [android.md](android.md) · [ios.md](ios.md)
