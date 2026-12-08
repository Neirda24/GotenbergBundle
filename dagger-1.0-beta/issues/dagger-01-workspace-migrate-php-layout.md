# The documented upgrade stops at its second command for a 0.x PHP module: `dagger workspace migrate` keeps a layout the PHP SDK refuses

| | |
| --- | --- |
| Repository | dagger/dagger |
| Kind | Bug, or gap between the CLI and the PHP SDK |
| Existing report | None found on 2026-12-08 |
| Tested with | Dagger v1.0.0-beta.31 (04ffbcb4), php-sdk v1.4.1 (785f05f, the default ref), macOS arm64, on 2026-12-08. First seen on v1.0.0-beta.28 |

---

### What happened

A 0.x PHP module created by `dagger init --sdk=php` has `dagger.json` at the repository root with `"source": ".dagger"`. The "Migrate to v1" page gives two commands, `dagger workspace migrate` then `dagger generate -y`. The second one fails:

1. `dagger workspace migrate -y` writes `dagger.toml` and a `dagger-module.toml` that keeps `source = ".dagger"` and `[runtime] source = "php"`. The SDK is installed as `github.com/dagger/php-sdk` without a ref, which resolves to its latest tag, v1.4.1 today.
2. `dagger generate -y` is refused:

   ```
   module at . is on the PHP runtime, which this SDK no longer generates, and cannot move to the generated entrypoint: its source is .dagger. See "Migrate from the built-in PHP runtime" in the php-sdk README
   ```

3. `dagger module migrate . -y` answers `No migration needed.`

The module keeps running on the built-in runtime, so `dagger call` still works, but generation is stuck for the whole scope. The way out is a manual move of the manifest and a manual edit of `dagger.toml`, which the PHP SDK's README names without describing.

After the migration, the CLI's next-step hint names `dagger module recommend` and `dagger cloud checks on`, not `dagger generate -y`.

### Steps to reproduce

1. With Dagger 0.21, create a module: `dagger init --sdk=php --source=.dagger`.
2. With Dagger 1.0 beta.31: `dagger workspace migrate -y`, then `dagger generate -y`.
3. Run `dagger module migrate . -y`.

### Expected

`dagger workspace migrate`, or `dagger module migrate`, moves the manifest next to the module's sources when the SDK needs it there. Failing that, `module migrate` says what is left to do instead of "No migration needed."
