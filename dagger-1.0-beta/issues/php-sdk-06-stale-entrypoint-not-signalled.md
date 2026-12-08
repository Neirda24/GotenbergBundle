# README: say that a source change needs `dagger generate`

| | |
| --- | --- |
| Repository | dagger/php-sdk |
| Kind | Documentation |
| Existing report | None found on 2026-12-08 |
| Tested with | Dagger `main` at 2511e7ae, php-sdk v1.4.1 (785f05f), macOS arm64, on 2026-12-08. First seen on v1.0.0-beta.28 with php-sdk v1.1.0 |

---

### What happened

The generated entrypoint holds a snapshot of the module: function names, signatures, roles and default paths. After a change in the PHP sources, every command keeps using the snapshot until `dagger generate` runs:

- a new `#[DaggerFunction]` is missing from `dagger functions`, `dagger call` and `dagger check -l`;
- a changed `#[DefaultPath]` still resolves to the old path, so a function reads the wrong directory without any error.

Coming from 0.x, where the runtime read the sources on every call, this looks like a broken module. Dagger's PHP reference page has the sentence for new functions and changed signatures. The README's "Generated entrypoint" section does not, and neither mentions default paths.

### Steps to reproduce

1. Create a module with `dagger module init php --name my-module -y`.
2. Add a function with `#[DaggerFunction]` to `src/MyModule.php`.
3. Run `dagger functions my-module`: the function is not listed, and nothing warns.
4. Run `dagger generate -y`, then the same command: it is listed.

### Expected

One sentence in the README's "Generated entrypoint" section: after editing the sources, default paths included, run `dagger generate` before `dagger call`. A warning when the sources differ from the ones the entrypoint was generated from would go further.
