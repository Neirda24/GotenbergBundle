# `dagger workspace migrate` keeps a module layout the PHP SDK refuses, and `dagger module migrate` finds nothing to do

| | |
| --- | --- |
| Repository | dagger/dagger |
| Kind | Bug, or gap between the CLI and the PHP SDK |
| Existing report | None found on 2026-11-23 |
| Tested with | Dagger v1.0.0-beta.28 (856a3dac), php-sdk v1.0.0 then main (5d28e2d, v1.1.0), macOS arm64 |

---

### What happened

A 0.x PHP module created by `dagger init --sdk=php` has `dagger.json` at the repository root with `"source": ".dagger"`. Migrating it takes three commands that each look successful and end on a refusal.

1. `dagger workspace migrate -y` writes `dagger.toml` and a `dagger-module.toml` that keeps `source = ".dagger"` and `[runtime] source = "php"`. The SDK is installed as `github.com/dagger/php-sdk` without a ref.
2. `dagger generate -y` works with that SDK version (v1.0.0 at the time).
3. After `dagger module update dagger-php-sdk@main`, `dagger generate -y` refuses the layout:

   ```
   module at . is on the PHP runtime, which this SDK no longer generates,
   and cannot move to the generated entrypoint: its source is .dagger
   ```

4. `dagger module migrate .` answers `No migration needed.`

The way out is a manual move of the manifest into `.dagger/` and a manual edit of `dagger.toml`, which only the PHP SDK's README describes, and only partly.

### Other things seen on the way

- `dagger workspace migrate --no-apply` prints line counts per file (`dagger.toml +12`, `dagger.json -12`), not the content, so there is nothing to review.
- After the migration, the next-step hint names `dagger module recommend` and `dagger cloud checks on`. The "Migrate to v1" page says the next step is `dagger generate -y`.
- The migration names the SDK module `dagger-php-sdk`, with source `github.com/dagger/php-sdk`. `dagger install dagger.io/sdk/php` names it `php-sdk`. Two projects migrated in the two ways need different `--dagger-php-sdk` and `--php-sdk` flags.
- The migration removes `/sdk` from `.dagger/.gitignore` while the manifest's `include` still has `!.dagger/sdk`.

### Steps to reproduce

1. With Dagger 0.21, create a module: `dagger init --sdk=php --source=.dagger`.
2. With Dagger 1.0 beta.28: `dagger workspace migrate -y`, `dagger module update dagger-php-sdk@main`, `dagger generate -y`.
3. Run `dagger module migrate .`.

### Expected

`dagger workspace migrate`, or `dagger module migrate`, moves the manifest next to the module's sources when the SDK needs it there. Failing that, `module migrate` says what is left to do instead of "No migration needed."
