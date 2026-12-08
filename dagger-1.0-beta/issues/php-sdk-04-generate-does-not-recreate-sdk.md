# `dagger generate` reports OK but does not recreate a missing `sdk/` directory

| | |
| --- | --- |
| Repository | dagger/php-sdk |
| Kind | Bug |
| Existing report | None found on 2026-12-08. Related: dagger/dagger#13774 (merged) makes `dagger generate` continue when the entrypoint module cannot load |
| Tested with | Dagger v1.0.0-beta.31 (04ffbcb4) and `main` at 2511e7ae, php-sdk v1.4.1 (785f05f) and the published-libraries preview (1ef2183), macOS arm64, on 2026-12-08. First seen on v1.0.0-beta.28 with php-sdk v1.1.0 |

---

### What happened

A module on the generated entrypoint cannot be loaded without its `sdk/` directory. When that directory is missing, `dagger generate` does not bring it back: the PHP SDK generator reports success and writes nothing.

```
$ rm -rf .dagger/sdk
$ dagger generate -y
== GENERATORS ==  ✔ 1 passed
✔ dag://dagger-php-sdk/generate?type:Generator=/dagger-php-sdk/generate&module=dagger-php-sdk 0.1s OK
== SKIPPED MODULES ==
✘ GotenbergBundle 0.0s ERROR
  ! loading module "…/.dagger": resolve module entrypoint source "./sdk/entrypoint": failed to make directory content hashed: stat .dagger/sdk/entrypoint: no such file or directory
INF no changes to apply
$ echo $?
0
```

`dagger generate --dagger-php-sdk -y`, which selects the SDK module alone, ends the same way. `dagger generate -y --require-load` and `dagger call -y dagger-php-sdk mod --path .dagger generate` exit 1 with the load error. After any of them, `sdk/` is still missing.

The exit code 0 is by design, and `--require-load` is there to change it. The gap is in the generator, which finds nothing to do for that scope.

### Why it matters

It forces every project to commit the generated `sdk/` directory: 215 files and about 19,000 lines here. In the PHP ecosystem, generated and vendored code stays out of the repository, so the first reaction to that commit is that something is wrong. Keeping `sdk/` out of Git and generating it in CI would be the natural setup, and it does not work:

| Setup | Result |
| --- | --- |
| `sdk/` ignored by the module's `.gitignore` | The module does not load: the engine applies `.gitignore` rules |
| `sdk/` absent, as in a CI checkout | No command recreates it, as shown above |
| `sdk/` untracked and listed in `.git/info/exclude` | Works, because the engine does not read that file; a CI checkout still has no `sdk/` |

The published-libraries preview shrinks the directory to 8 files, and the limit stays the same.

### Steps to reproduce

1. Create a module with `dagger module init php --name my-module -y`.
2. Delete `.dagger/modules/my-module/sdk`.
3. Run `dagger generate -y`, then `dagger functions`.

### Expected

`dagger generate` recreates `sdk/` from the module's sources when `dagger-module.toml` names an entrypoint whose files are missing.

### Suggestion

- Let the generator run for a scope whose entrypoint directory does not exist, instead of treating it as nothing to do.
- Say in the README why `sdk/` is committed. Today it has one line: "Commit `sdk/` and `composer.lock`: a module loaded from Git needs them."
