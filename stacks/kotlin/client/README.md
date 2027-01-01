# Kotlin Multiplatform & Compose client

**Status:** Active
**Last updated:** 2026-12-26

Engineering handbook for Kotlin Multiplatform (`commonMain`, Android, iOS) mobile applications using Compose Multiplatform, MVI state machines, and thin platform shells.

## Chapters

| Topic | Document | Focus |
|---|---|---|
| Principles | [principles.md](principles.md) | Client invariants, KISS/DRY/SOLID/YAGNI, clean boundaries |
| Local setup | [setup.md](setup.md) | JDK, Android SDK, Xcode, Kotlin/Gradle toolchain setup |
| Library stack | [library-stack.md](library-stack.md) | Ktor, Koin, SQLDelight, Navigation 3, Kotlinx Serialization/Datetime |
| KMP source sets | [kmp-source-sets.md](kmp-source-sets.md) | `commonMain` vs `androidMain` vs `iosMain`, `expect`/`actual`, DI wiring |
| Architecture | [architecture.md](architecture.md) | Clean module boundaries (`commonMain` → `data` → `presentation` → `di` → settings) |
| Presentation & MVI | [presentation-mvi.md](presentation-mvi.md) | Immutable `State`, one action path (`onScreenAction`) and one event path (`onScreenEvent`), Compose previews |
| Data & realtime | [data-and-realtime.md](data-and-realtime.md) | Repository pattern, offline-first cache, WebSocket reconnect/heartbeat |
| Platform shells | [platform-shells.md](platform-shells.md) | Keeping Android & iOS host wrappers thin (`commonMain` owns business logic) |
| Android platform | [android.md](android.md) | Lifecycle, WorkManager/push notifications, Keystore, edge-to-edge UI |
| iOS platform | [ios.md](ios.md) | SKIE/Swift interop, Keychain, APNs, Xcode build integration |
| Security & crypto | [security-and-cryptography.md](security-and-cryptography.md) | Zeroize secrets, hardware-backed keys, TLS pinning, no cleartext PII logs |
| Testing & performance | [testing-and-performance.md](testing-and-performance.md) | `commonTest`, Turbine/coroutines-test, recomposition & startup budgets |
| Acceptance QA | [acceptance.md](acceptance.md) | Device/emulator black-box verification before marking work done |
| Tools & commands | [tools.md](tools.md) | Standard Gradle verify/test/lint commands |
| Code samples | [code-samples.md](code-samples.md) | Reference ViewModel, Repository, Ktor client, SQLDelight queries |

## Module addition order

When creating a new feature or core module in a KMP client repository:
1. Shared domain / API models and `commonMain` contracts
2. `data` implementation (`androidMain` / `iosMain` bindings if hardware/OS-specific)
3. `presentation` (MVI state, reducer/ViewModel, Compose screens, Nav3 route entries)
4. `di` module bindings
5. `settings.gradle.kts` inclusion and umbrella module export

## Navigation

- Up: [Kotlin stack](../README.md) · [Shared foundations](../../../shared/README.md)
- Sibling: [Backend services](../backend/README.md) · [Templates](../templates/README.md)
