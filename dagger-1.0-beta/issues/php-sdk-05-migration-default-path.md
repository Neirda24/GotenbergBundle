# Migrating a 0.x module: `#[DefaultPath('.')]` silently changes meaning, and the README stops halfway

| | |
| --- | --- |
| Repository | dagger/php-sdk |
| Kind | Documentation gap, with a silent behaviour change |
| Existing report | None found on 2026-11-23 |
| Tested with | Dagger v1.0.0-beta.28 (856a3dac), php-sdk v1.1.0 (5d28e2d), macOS arm64 |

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

`dagger workspace migrate -y` keeps that layout. With the PHP SDK module on `main`, `dagger generate -y` then refuses it:

```
module at . is on the PHP runtime, which this SDK no longer generates,
and cannot move to the generated entrypoint: its source is .dagger
```

### What happened

The README section "Migrate from the built-in PHP runtime" says to move `dagger-module.toml` into `.dagger/` and to drop `source` and `include`. Two things are left to discover.

**1. `dagger.toml` has to be edited by hand.** The README says so itself: "This README does not cover updating `dagger.toml` after such a move". What worked:

```toml
[modules.GotenbergBundle]
source = ".dagger"
main = true

[sdks.php.scopes.".dagger"]
is-module = true
name = "GotenbergBundle"
```

**2. `#[DefaultPath('.')]` no longer points to the repository root.** It now resolves to `.dagger/`, the directory of the manifest. Nothing fails: the functions run and read the wrong files. Here, a function that reads `composer.json` silently read `.dagger/composer.json`.

The fix is `#[DefaultPath('/')]`, the workspace root. `#[Ignore]` still applies to it. The change only takes effect after `dagger generate -y`, because default paths are part of the generated entrypoint.

### Steps to reproduce

1. Take a 0.x PHP module with `"source": ".dagger"` and a function that has `#[DefaultPath('.')] Directory $source`.
2. Run `dagger workspace migrate -y`, then `dagger module update dagger-php-sdk@main`.
3. Move the manifest as the README says, edit `dagger.toml` as above, add `!/composer.lock` to `.dagger/.gitignore` if a parent rule ignores it, and run `dagger generate -y`.
4. Call the function and look at what `$source` contains.

### Expected

The README section covers the whole move:

- the `dagger.toml` entries to write;
- the change of meaning of relative default paths, and `#[DefaultPath('/')]` as its replacement.

A warning at generation time, when a moved module still has relative default paths, would catch the silent part.
