# `dagger lock update` never removes entries that nothing uses any more

| | |
| --- | --- |
| Repository | dagger/dagger |
| Kind | Feature request |
| Existing report | None found on 2026-12-08. dagger/dagger#14202 (closed) added selectors to `lock update`, without a prune |
| Tested with | Dagger v1.0.0-beta.31 (04ffbcb4) and `main` at 2511e7ae, macOS arm64, on 2026-12-08. First seen on v1.0.0-beta.28 |

---

### What happened

`dagger.lock` only grows. After the SDK module moved from v1.0.0 to `main`, and its dependency `sdk-helpers` from v1.0.8 to v1.0.11, `dagger lock update` refreshed the pinned commits and kept every old entry:

```
["","git-sha",["github.com/dagger/php-sdk","refs/tags/v1.0.0"],"65914b4…"]
["","git-latest",["github.com/dagger/sdk-helpers",["version","v1.0.8"]],"refs/tags/v1.0.8"]
["","git-latest",["github.com/dagger/sdk-helpers",["version","v1.0.9"]],"refs/tags/v1.0.9"]
```

`dagger lock` has `list` and `update`, and nothing to remove them. After one day of use, deleting the file and rebuilding it dropped 9 of its Git entries.

The only way to get a clean file is to delete `dagger.lock` and let the next commands rebuild it. That has a cost of its own: an image is pinned the first time a function pulls it, so the rebuilt lock stays partial until every function has run. Here, `php:8.1` to `php:8.6`, `node` and `zizmor` only came back after the whole test matrix and the CI checks ran again. A lock committed after a partial local run pins only part of the CI, which the lockfile docs could say.

### Steps to reproduce

1. In a workspace with a lockfile, change the ref of an installed module: `dagger module update php-sdk@main`.
2. Run `dagger lock update`.
3. Read `dagger.lock`: the entries of the previous ref are still there.

### Expected

A way to drop the entries no module or function refers to: `dagger lock prune`, or `dagger lock update --prune`.

### Related surprise

A 1.0 CLI run in a 0.x project that is not migrated yet writes an untracked `dagger.lock` there. `dagger check -l` does it, and so do `dagger generate --help`, `dagger check --help` and `dagger call --help`; `dagger version` does not. A line in the output saying that a lockfile was written would avoid committing it by accident, and a `--help` should probably write nothing.
