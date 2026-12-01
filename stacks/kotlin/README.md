# Kotlin

**Status:** Active
**Last updated:** 2026-12-01

Stack engineering knowledge for Kotlin Multiplatform clients, Android/iOS thin platform shells, Gradle multi-module builds, and Spring Boot Kotlin microservices.

## Shared foundations

Before Kotlin stack chapters, apply:
- [Engineering principles](../../shared/principles/README.md)
- [API conventions & RFC 9457](../../shared/api/README.md)
- [Security, E2EE & cryptography](../../shared/security/README.md)
- [CI/CD & GitFlow](../../shared/cicd/README.md)
- [Test stack](../test/README.md) · [AI workflow](../ai/README.md)

## Structure

| Area | Entry point | Scope |
|---|---|---|
| Core Kotlin | [language.md](language.md) | Idiomatic Kotlin, coroutines, serialization, error handling, strict types |
| Gradle builds | [gradle.md](gradle.md) | Version catalogs (`libs.versions.toml`), convention plugins, build cache, JVM targets |
| KMP & Compose client | [client/README.md](client/README.md) | `kmp-android-client`: MVI + Nav3, KMP source sets, SQLDelight/Ktor, thin Android/iOS shells |
| Backend services | [backend/README.md](backend/README.md) | `spring-kotlin-service` and JVM backend conventions |
| Stack templates | [templates/README.md](templates/README.md) | Templates for Kotlin chapters and module READMEs |

## Navigation

- Up: [Stacks](../README.md) · [Knowledge map](../../MAP.md)
- Child indexes: [client/](client/README.md) · [backend/](backend/README.md) · [templates/](templates/README.md)
