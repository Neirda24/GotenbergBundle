# `dagger generate` reports OK but does not recreate a missing `sdk/` directory

| | |
| --- | --- |
| Repository | dagger/php-sdk |
| Kind | Bug |
| Existing report | None found on 2026-11-23. Related: dagger/dagger#13774 (merged) makes `dagger generate` continue when the entrypoint module cannot load |
| Tested with | Dagger v1.0.0-beta.28 (856a3dac), php-sdk v1.1.0 (5d28e2d), macOS arm64 |

---

### What happened

A module on the generated entrypoint cannot be loaded without its `sdk/` directory. When that directory is missing, `dagger generate` does not bring it back: the PHP SDK generator reports success and writes nothing.

```
$ rm -rf .dagger/sdk
$ dagger generate -y
== GENERATORS ==  ✔ 1 passed
✔ dag://?generator=dagger-php-sdk/generate 0.8s OK
== SKIPPED MODULES ==
✘ GotenbergBundle 0.0s ERROR
  ! loading module "…/.dagger": resolve module entrypoint source "./sdk/entrypoint":
    failed to make directory content hashed: stat .dagger/sdk/entrypoint: no such file or directory
INF no changes to apply
$ echo $?
0
```

`dagger generate --php-sdk -y` exits 1 with the same load error, and `dagger call -y dagger-php-sdk mod --path .dagger generate` fails with `load workspace: . ERROR`. After any of them, `sdk/` is still missing.

### Why it matters

It forces every project to commit the generated `sdk/` directory: 215 files and about 21,000 lines here. In the PHP ecosystem, generated and vendored code stays out of the repository, so the first reaction to that commit is that something is wrong. Keeping `sdk/` out of Git and generating it in CI would be the natural setup, and it does not work:

| Setup | Result |
| --- | --- |
| `sdk/` ignored by the module's `.gitignore` | The module does not load: the engine applies `.gitignore` rules |
| `sdk/` absent, as in a CI checkout | No command recreates it, as shown above |
| `sdk/` untracked and listed in `.git/info/exclude` | Works, because the engine does not read that file; a CI checkout still has no `sdk/` |

### Steps to reproduce

1. Create a module with `dagger module init php --name my-module -y`.
2. Delete `.dagger/modules/my-module/sdk`.
3. Run `dagger generate -y`, then `dagger functions`.

### Expected

`dagger generate` recreates `sdk/` from the module's sources when `dagger-module.toml` names an entrypoint whose files are missing.

### Suggestion

- Let the generator run for a scope whose entrypoint directory does not exist, instead of treating it as nothing to do.
- Say in the README why `sdk/` is committed. Today it has one line: "Commit `sdk/` and `composer.lock`: a module loaded from Git needs them."
