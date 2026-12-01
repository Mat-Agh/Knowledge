<!--
Use for: Writing a reusable PHP knowledge chapter under stacks/php/<area>/<topic>.md.
Delete all HTML hint comments before committing.
-->

# <PHP Topic Title>

**Status:** Active
**Last updated:** YYYY-MM-DD

<One-paragraph scope and rationale.>

## Rules & conventions

- PHP baseline: `PHP <8.x>` (`declare(strict_types=1);`)
- Static analysis: `<PHPStan level / Psalm>`

## Patterns & examples

```php
<?php

declare(strict_types=1);
```

## Verification commands

```bash
composer validate --strict
vendor/bin/phpstan analyse
vendor/bin/phpunit
```

## Navigation

- Up: [<Area>](README.md) · [PHP stack](../README.md)
