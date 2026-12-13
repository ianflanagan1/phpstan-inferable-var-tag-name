# phpstan-inferable-var-tag-name

A PHPStan rule that reports a variable name in a `@var` tag (also `@phpstan-var` and `@psalm-var`) where PHPStan infers the target without it.

## Installation

```sh
composer require --dev ianflanagan1/phpstan-inferable-var-tag-name
```

With [phpstan/extension-installer](https://github.com/phpstan/extension-installer) the rule is enabled automatically. Otherwise, include it in your `phpstan.neon`:

```neon
includes:
    - vendor/ianflanagan1/phpstan-inferable-var-tag-name/rules.neon
```

Requires PHP 8.3+ and PHPStan 2.1+.

## What it reports

```php
/** @var list<int> $ids */   // reported
$ids = $repository->ids();

/** @var list<int> */        // preferred
$ids = $repository->ids();
```

PHPStan infers the target for:

- the variable assigned, by value or by reference
- the variable returned
- a single `static` variable
- a single property, including a promoted constructor property

The name is still required, and not reported, above `foreach`, destructuring, a statement declaring several variables or properties, or a docblock with several `@var` tags.

Identifier: `varTag.inferableName`. To ignore one occurrence, add `// @phpstan-ignore varTag.inferableName` to the line.

## Development

The tools come from [devbox](https://www.jetify.com/devbox) and the tasks from [Task](https://taskfile.dev):

```sh
devbox run -- task setup   # once after cloning: install the Composer dependencies and turn on the git pre-commit hook
devbox run -- task check   # Pint, PHPStan and PHPUnit, failing on any problem
```

Before each commit the hook runs `task pre-commit`, which formats with Pint, then runs PHPStan and PHPUnit. Stage everything first (`git add -A`): the hook refuses a commit that leaves changes unstaged or files untracked.

To run parallel Claude Code sessions, each in its own worktree, start each with `task agent:start` from the repository root. That needs the agent-worktrees repository checked out at `~/projects/go/agent-worktrees`; the other tasks work without it.

The test in `tests/` is built on PHPStan's `RuleTestCase`, with fixture files in `tests/data/`. The fixtures break the rule on purpose, so PHPStan and Pint skip them.

## License

MIT
