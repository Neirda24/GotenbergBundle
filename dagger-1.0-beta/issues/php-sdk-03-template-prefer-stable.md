# Module template: `minimum-stability: dev` without `prefer-stable` makes the staleness check fail over time

| | |
| --- | --- |
| Repository | dagger/php-sdk |
| Kind | Bug |
| Existing report | None found on 2026-12-08 |
| Tested with | Dagger `main` at 2511e7ae, php-sdk v1.4.1 (785f05f), macOS arm64, on 2026-12-08. First seen on v1.0.0-beta.28 with php-sdk v1.1.0 |

---

### What happened

`dagger module init php` writes a `composer.json` with `"minimum-stability": "dev"` and no `prefer-stable`. Composer then resolves 27 of the module's dependencies to their development branches, for example:

- `symfony/console` 7.4.x-dev
- `guzzlehttp/guzzle` 8.7.x-dev
- `nikic/php-parser` dev-master
- `psr/log` dev-master

Each commit on one of those branches changes the `composer.lock` that generation produces. A few hours after a clean `dagger generate -y`, with no change in the repository, `dagger check` failed:

```
✘ dag://?check=php-sdk/generate/stale ERROR
! generated files are not up to date
  diff --git a/.dagger/composer.lock b/.dagger/composer.lock
  -                "reference": "0c0bc13c6d0d2b07e5aa7dbac9a2199d06eac391"
  +                "reference": "f6c6069a8bbf53bb4b8fa4342106d5b06471e3c0"
```

That diff is the `symfony/console` entry. In CI, the staleness check fails on unrelated pull requests.

### Steps to reproduce

1. Run `dagger module init php --name my-module -y`, then `dagger generate -y`, and commit.
2. Count the development versions in the lock: `grep -c '"version": ".*dev' .dagger/modules/my-module/composer.lock` prints 27.
3. Wait until one of those branches gets a commit, then run `dagger check`. To see it at once, replace the `reference` of `symfony/console` in the lock with its parent commit.

### Expected

The staleness check only fails when the module's sources or the SDK change.

### Fix that worked here

Add `"prefer-stable": true` to the module's `composer.json`, delete the module's `composer.lock`, then run `dagger generate -y`. The lock then holds one development version, `dagger/dagger`, which the `*@dev` requirement already allows.

Deleting the lock matters: generation runs `composer update --minimal-changes`, which keeps what the lock already pins. With `prefer-stable` alone, 17 development versions stayed.

### Suggestion

Set `"prefer-stable": true` in the template (`templates/common/composer.json.tmpl`).
