# `dagger generate` fails when a parent `.gitignore` ignores `composer.lock`

| | |
| --- | --- |
| Repository | dagger/php-sdk |
| Kind | Bug, or missing guard |
| Existing report | None found on 2026-11-23 (the repository has no issue yet) |
| Tested with | Dagger v1.0.0-beta.28 (856a3dac), php-sdk v1.1.0 (5d28e2d), macOS arm64 |

---

### What happened

A PHP library usually ignores `composer.lock` at the root of its repository, with an unanchored rule:

```gitignore
composer.lock
```

That rule also hides the `composer.lock` of a Dagger module that lives in the same repository. `dagger module init` succeeds, but every later `dagger generate` fails:

```
composer update --with-all-dependencies --minimal-changes dagger/dagger
Cannot update only a partial set of packages without a lock file present
```

The error names neither the module's `composer.lock` nor the ignore rule, so the cause is hard to find.

### Steps to reproduce

1. Take a repository whose root `.gitignore` has the line `composer.lock`.
2. Run `dagger init`, `dagger install dagger.io/sdk/php`, then `dagger module init php --name my-module -y`.
3. Edit `.dagger/modules/my-module/src/MyModule.php`.
4. Run `dagger generate -y`.

The same happens when a 0.x module moves to the generated entrypoint: the 0.x runtime never needed a committed `composer.lock`.

### Expected

Generation works, or its error names the rule that hides `composer.lock`.

### Workaround

Add `!/composer.lock` to the module's own `.gitignore`, before the `!/sdk/` lines. The root rule can stay.

```gitignore
/vendor
!/composer.lock
!/sdk/
!/sdk/**
```

Placed after the `!/sdk/` lines, the rule makes generation append them again (the README documents that order).

### Suggestion

The README says an ignore rule above the module still applies and asks to remove it. A PHP library cannot: its own `composer.lock` must stay ignored. Generation already appends `!/sdk/` and `!/sdk/**` to the module's `.gitignore`; it could append `!/composer.lock` the same way.
