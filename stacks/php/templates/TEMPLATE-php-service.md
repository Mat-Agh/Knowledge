<!--
Use for: Documenting a specific PHP project's runtime setup and gates in its own repo.
Delete all HTML hint comments before committing.
-->

# <Service / App Name> (PHP)

## Setup

```bash
composer install --no-interaction
cp .env.example .env
```

## Dev server & gates

- Dev server: `<command and port flag>`
- Static analysis & lint: `<composer script>`
- Tests: `<phpunit / pest command>`
