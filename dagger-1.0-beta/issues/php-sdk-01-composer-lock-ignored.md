# The first `dagger check` and every `dagger generate` fail when a parent `.gitignore` ignores `composer.lock`

| | |
| --- | --- |
| Repository | dagger/php-sdk |
| Kind | Bug |
| Existing report | None found on 2026-12-08 (the repository has no issue yet) |
| Tested with | Dagger v1.0.0-beta.31 (04ffbcb4) and `main` at 2511e7ae, php-sdk v1.4.1 (785f05f), macOS arm64, on 2026-12-08. First seen on v1.0.0-beta.28 with php-sdk v1.1.0 |

---

### What happened

A PHP library usually ignores `composer.lock` at the root of its repository, with an unanchored rule:

```gitignore
composer.lock
```

That rule also hides the `composer.lock` of a Dagger module that lives in the same repository. `dagger module init php` succeeds, then the first `dagger check` and every `dagger generate` fail:

```
✘ dag://?check=php-sdk/generate/stale ERROR
  ✘ withExec composer update --with-all-dependencies --minimal-changes dagger/dagger ERROR
  ┃ Cannot update only a partial set of packages without a lock file present. Run `composer update` to generate a lock file.
```

The error names neither the module's `composer.lock` nor the ignore rule, so the cause is hard to find. In the same repository without that one root rule, the first `dagger check` passes.

### Steps to reproduce

1. Take a repository whose root `.gitignore` has the line `composer.lock`.
2. Run `dagger init`, `dagger install dagger.io/sdk/php`, then `dagger module init php --name my-module -y`.
3. Run `dagger check`.

The same happens when a 0.x module moves to the generated entrypoint: the 0.x runtime never needed a committed `composer.lock`.

### Expected

Generation works, or its error names the rule that hides `composer.lock`.

### Workaround

Add `!/composer.lock` to the module's own `.gitignore`, then run `dagger generate -y`. The root rule can stay.

```gitignore
/vendor/
!/composer.lock
!/sdk/
!/sdk/**
```

The line goes before the `!/sdk/` lines: placed after them, generation appends them again (the README documents that order).

### Suggestion

The README says an ignore rule above the module still applies and asks to remove it. A PHP library cannot: its own `composer.lock` must stay ignored. Generation already appends `!/sdk/` and `!/sdk/**` to the module's `.gitignore`; it could append `!/composer.lock` the same way.

A likely cause, read in `mod.dang`: `composerCommand` picks `composer update` because its `fileExists("composer.lock")` test sees the file, while the container's source is copied with `gitignore: true` and does not have it.
