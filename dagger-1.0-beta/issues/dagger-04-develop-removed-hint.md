# `dagger develop` is gone, and its error does not point to `dagger generate`

| | |
| --- | --- |
| Repository | dagger/dagger |
| Kind | Feature request (migration experience) |
| Existing report | None found on 2026-11-23 |
| Tested with | Dagger v1.0.0-beta.28 (856a3dac), macOS arm64 |

---

### What happened

Every contributor guide written for Dagger 0.x tells people to run `dagger develop` after cloning or after changing the module. With a 1.0 CLI:

```
$ dagger develop
Error: unknown command or file "develop" for "dagger"
```

The "Migrate to v1" page documents the removal, but a contributor who follows a project's `CONTRIBUTING.md` never opens that page.

### Expected

A stub that says what replaces the command, as `dagger update` already has:

```
$ dagger develop
Error: "dagger develop" was removed in 1.0: run "dagger generate" instead
```
