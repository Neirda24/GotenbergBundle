# Source changes are ignored until `dagger generate`, and nothing says so

| | |
| --- | --- |
| Repository | dagger/php-sdk |
| Kind | Feature request (developer experience) |
| Existing report | None found on 2026-11-23 |
| Tested with | Dagger v1.0.0-beta.28 (856a3dac), php-sdk v1.1.0 (5d28e2d), macOS arm64 |

---

### What happened

The generated entrypoint holds a snapshot of the module: function names, signatures, roles and default paths. After a change in the PHP sources, every command keeps using the snapshot until `dagger generate` runs:

- a new `#[DaggerFunction]` is missing from `dagger functions`, `dagger call` and `dagger check -l`;
- a changed `#[DefaultPath]` still resolves to the old path, so a function reads the wrong directory without any error.

Coming from 0.x, where the runtime read the sources on every call, this looks like a broken module. Only the `stale` check reveals it, and only for someone who runs `dagger check`.

### Steps to reproduce

1. Create a module with `dagger module init php --name my-module -y`.
2. Add a function with `#[DaggerFunction]` to `src/MyModule.php`.
3. Run `dagger functions`: the function is not listed.
4. Run `dagger generate -y`, then `dagger functions`: it is listed.

### Expected

Either of these would be enough:

- a warning when the sources differ from the ones the entrypoint was generated from, on any command that loads the module;
- a sentence in the README's "Generated entrypoint" section: after editing the sources, run `dagger generate` before `dagger call`.
