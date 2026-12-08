# With Dagger 1.0, a second use of the action in a job fails: `flag --silent is not supported by command "dagger version"`

| | |
| --- | --- |
| Repository | dagger/dagger-for-github |
| Kind | Bug |
| Existing report | None found on 2026-12-08 |
| Tested with | dagger/dagger-for-github v8.4.1 (27b130b) with Dagger v1.0.0-beta.28 on an `ubuntu-latest` GitHub-hosted runner, on 2026-11-23. The probe alone with v1.0.0-beta.31 and `main` at 2511e7ae, on 2026-12-08 |

---

### What happened

A job that uses the action in two steps passes the first one and fails the second in about 50 ms, before running anything:

```
Error: flag --silent is not supported by command "dagger version"
##[error]Process completed with exit code 1.
```

When a `dagger` binary is already on the `PATH`, the install step probes its version with:

```bash
version="$(dagger --silent version | cut --fields 2 --delimiter ' ')"
```

The 1.0 CLI refuses `--silent` on `dagger version`, and the step runs with `set -o pipefail`, so the action stops there. A 0.21 CLI accepts the flag. The probe is the same on the action's `main` branch.

Dropping the flag is not enough, because the output changed too:

```
$ dagger version          # 0.21.12
dagger v0.21.12 (image://registry.dagger.io/engine:v0.21.12) darwin/arm64/v8

$ dagger version          # 1.0.0-beta.31
version:     v1.0.0-beta.31
commit:      04ffbcb4
dirty:       no
platform:    darwin/arm64/v8
runner-host: image://registry.dagger.io/engine:v1.0.0-beta.31
```

`cut --fields 2 --delimiter ' '` returns the version on the first format. On the second it returns four empty lines and the engine URL, which never equals the wanted version: the action would install the CLI again on every use.

### Steps to reproduce

```yaml
jobs:
  checks:
    runs-on: 'ubuntu-latest'
    steps:
      - uses: actions/checkout@v7
      - uses: dagger/dagger-for-github@v8.4.1
        with:
          version: '1.0.0-beta.28'
          call: 'php-cs-fixer check'
      - uses: dagger/dagger-for-github@v8.4.1 # fails here
        with:
          version: '1.0.0-beta.28'
          call: 'test phpstan'
```

Seen with 1.0.0-beta.28. The probe fails the same way with 1.0.0-beta.31 and with a CLI built from `main`.

### Expected

The second step finds the installed CLI, skips the installation and runs its command.

### Workaround

Use the action once, without `call`, to install the CLI, then call `dagger` in plain `run` steps:

```yaml
      - uses: dagger/dagger-for-github@v8.4.1
        with:
          version: '1.0.0-beta.31'
      - run: dagger --progress plain call php-cs-fixer check
      - run: dagger --progress plain call test phpstan
```

### Suggestion

Probe without the flag and read both formats, for example:

```bash
version="$(dagger version 2>/dev/null | awk '/^dagger / {print $2} /^version:/ {print $2}')"
```

That line returns `v0.21.12`, `v1.0.0-beta.31` and `v1.0.0-beta.32` with the three CLIs. It is not tested inside the action.
