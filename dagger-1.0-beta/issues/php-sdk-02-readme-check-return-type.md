# README: a `#[Check]` function cannot return `Container` on a 1.0 module

| | |
| --- | --- |
| Repository | dagger/php-sdk |
| Kind | Documentation bug, plus a missing validation |
| Existing report | None found on 2026-12-08. Related: dagger/dagger#13991 (open) discusses richer check results |
| Tested with | Dagger `main` at 2511e7ae, php-sdk v1.4.1 (785f05f), macOS arm64, on 2026-12-08. First seen on v1.0.0-beta.28 with php-sdk v1.1.0 |

---

### What happened

The "Function roles" table of the README gives "`Container` or `void`" as the return type of a `#[Check]` function, and its example returns a `Container`:

```php
#[DaggerFunction, Check]
public function lint(): Container
{
    return core()->container()->from('php:8.4-cli')->withExec(['php', '--version']);
}
```

On a module at engine v1.0.0 or later, the engine refuses that function. Generation passes, then the module no longer loads:

```
check GotenbergBundle.lint must return Void
```

Dagger's own PHP reference page already says that a check must return `void`. The README is the one left behind.

### Steps to reproduce

1. Create a module with `dagger module init php --name my-module -y`.
2. Add a function with `#[DaggerFunction, Check]` that returns a `Container`, as in the README.
3. Run `dagger generate -y`: it passes.
4. Run `dagger check -l`: the module fails to load with the message above.

### Expected

- The README table and example use `void`, with `->sync()` to run the container:

  ```php
  #[DaggerFunction, Check]
  public function lint(): void
  {
      core()->container()->from('php:8.4-cli')->withExec(['php', '--version'])->sync();
  }
  ```

- Generation rejects a `#[Check]` that does not return `void`, with the engine's message, instead of writing an entrypoint that does not load.
