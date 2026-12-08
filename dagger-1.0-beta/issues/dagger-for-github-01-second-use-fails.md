# With Dagger 1.0, a second use of the action in a job fails: `flag --silent is not supported by command "dagger version"`

| | |
| --- | --- |
| Repository | dagger/dagger-for-github |
| Kind | Bug |
| Existing report | None found on 2026-11-23 |
| Tested with | dagger/dagger-for-github v8.4.1 (27b130b), Dagger v1.0.0-beta.28, `ubuntu-latest` GitHub-hosted runner |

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

The 1.0 CLI refuses `--silent` on `dagger version`, and the step runs with `set -o pipefail`, so the action stops there. A 0.21 CLI accepts the flag.

Dropping the flag is not enough, because the output changed too:

```
$ dagger version          # 0.21.12
dagger v0.21.12 (image://registry.dagger.io/engine:v0.21.12) darwin/arm64/v8

$ dagger version          # 1.0.0-beta.28
version:     v1.0.0-beta.28
commit:      856a3dac
dirty:       no
platform:    darwin/arm64/v8
runner-host: image://registry.dagger.io/engine:v1.0.0-beta.28
```

`cut --fields 2 --delimiter ' '` returns the version on the first format and nothing useful on the second.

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

Failed job: https://github.com/Neirda24/GotenbergBundle/actions/runs/45208315636/job/137809993190

### Expected

The second step finds the installed CLI, skips the installation and runs its command.

### Workaround

Use the action once, without `call`, to install the CLI, then call `dagger` in plain `run` steps:

```yaml
      - uses: dagger/dagger-for-github@v8.4.1
        with:
          version: '1.0.0-beta.28'
      - run: dagger --progress plain call php-cs-fixer check
      - run: dagger --progress plain call test phpstan
```

### Suggestion

Probe without the flag and read both formats, for example:

```bash
version="$(dagger version 2>/dev/null | awk '/^dagger / {print $2} /^version:/ {print $2}')"
```

That line returns `v0.21.12` and `v1.0.0-beta.28` with the two CLIs on macOS. It is not tested inside the action.
