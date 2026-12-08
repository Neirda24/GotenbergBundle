# Migrating a 0.x module whose `source` is `.dagger`: the README's steps do not fit a PHP library, and the other route is not described

| | |
| --- | --- |
| Repository | dagger/php-sdk |
| Kind | Documentation gap, a missing guard and a silent behaviour change |
| Existing report | None found on 2026-12-08 |
| Tested with | Dagger v1.0.0-beta.31 (04ffbcb4), php-sdk v1.4.1 (785f05f), macOS arm64, on 2026-12-08. First seen on v1.0.0-beta.28 with php-sdk v1.1.0 |

---

### Context

A module created with Dagger 0.x by `dagger init --sdk=php` has its manifest at the repository root and its code in `.dagger/`:

```json
{
  "name": "GotenbergBundle",
  "engineVersion": "v0.21.7",
  "sdk": { "source": "php" },
  "include": ["!.dagger/sdk", "!.dagger/vendor"],
  "source": ".dagger"
}
```

After `dagger workspace migrate -y`, the first `dagger generate -y` refuses that layout and points to the README:

```
module at . is on the PHP runtime, which this SDK no longer generates, and cannot move to the generated entrypoint: its source is .dagger. See "Migrate from the built-in PHP runtime" in the php-sdk README
```

### What happened

**1. The README's numbered steps cannot be applied to a PHP library.** They move `composer.json`, `composer.lock` and `src/` from the source directory up into the module directory, here the repository root. A library already has its own `composer.json` and `src/` there.

**2. The other route is named, not described.** The README says that moving `dagger-module.toml` into the source directory also works, and that it "does not cover updating `dagger.toml` after such a move". What worked, with `source` and `include` removed from the moved manifest:

```toml
[modules.GotenbergBundle]
source = ".dagger"
main = true

[sdks.php.scopes.".dagger"]
is-module = true
```

**3. A forgotten scope key makes generation write into the project itself.** With the module's `source` changed to `.dagger` and the scope key left as `"."`, `dagger generate -y` exits 0 and treats the repository root as a module. It adds `"dagger/dagger": "*@dev"` and a path repository to the library's own `composer.json`, appends to the root `.gitignore`, and creates `dagger-module.toml` and `sdk/` at the root.

**4. `#[DefaultPath('.')]` no longer points to the repository root.** It now resolves to `.dagger/`, the directory of the manifest. Nothing fails when the path exists in both places: the functions run and read the wrong files. Here, a function that reads `composer.json` silently read `.dagger/composer.json`. The fix is `#[DefaultPath('/')]`, the workspace root, and `#[Ignore]` still applies to it. The change only takes effect after `dagger generate -y`, because default paths are part of the generated entrypoint.

### Steps to reproduce

1. Take a 0.x PHP module with `"source": ".dagger"` and a function that has `#[DefaultPath('.')] Directory $source`.
2. Run `dagger workspace migrate -y`, then `dagger generate -y`: refused.
3. Move `dagger-module.toml` into `.dagger/`, remove `source` and `include` from it, and set the module's `source` to `.dagger` in `dagger.toml`. Run `dagger generate -y` before renaming the scope key: the root `composer.json` is modified.
4. Undo that, rename the scope key to `".dagger"`, add `!/composer.lock` to `.dagger/.gitignore` if a parent rule ignores it, and run `dagger generate -y`.
5. Call the function and look at what `$source` contains.

### Expected

- The README section describes the manifest-move route in full: the `dagger.toml` entries to write, and `#[DefaultPath('/')]` as the replacement for relative default paths.
- Generation refuses a scope whose directory has no manifest, instead of creating a module there.
- A warning at generation time, when a moved module still has relative default paths, would catch the silent part.
