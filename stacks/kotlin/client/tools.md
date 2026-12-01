# Client tools and commands

**Status:** Active
**Last updated:** 2026-10-20

Replace every `<…>` once the real command has run successfully.

## Prerequisites

| Tool | Role |
|---|---|
| JDK compatible with the Gradle wrapper | Builds |
| Android Studio and SDK (API per the catalog) | Android builds, emulator |
| Xcode (macOS only) | iOS shell |
| `git` | Branching per CICD.md |

Setup per OS: [setup.md](setup.md).

## Everyday loop

```bash
cp secrets.defaults.properties secrets.properties   # ignored; fill only required keys
./gradlew projects
./gradlew :androidApp:assembleBetaDebug --no-daemon
```

## Gates

```bash
./gradlew check verifyLocalization --no-daemon
./gradlew :androidApp:assembleBetaDebug :androidApp:assembleProdDebug --no-daemon
git diff --check
```

Discover module tasks with `./gradlew tasks --all` and run the smallest affected
set. Never invoke tasks for modules absent from `settings.gradle.kts`.

## Repo scripts

| Script | Purpose |
|---|---|
| `<scripts/verify-*.sh>` | `<static privacy or policy check>` |

## Navigation

- Up: [Kotlin Multiplatform client](README.md) · [Kotlin](../README.md)
