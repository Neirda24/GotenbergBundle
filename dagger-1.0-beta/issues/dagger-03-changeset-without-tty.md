# With `--progress plain`, `logs`, `dots` or `--silent`, a function that returns a Changeset fails without a TTY: `huh: could not open a new TTY`

| | |
| --- | --- |
| Repository | dagger/dagger |
| Kind | Bug |
| Existing report | None found on 2026-12-08 |
| Tested with | Dagger v1.0.0-beta.31 (04ffbcb4) and `main` at 2511e7ae, macOS arm64 and Linux arm64, on 2026-12-08. First seen on v1.0.0-beta.28 |

---

### What happened

`dagger call` on a function that returns a `Changeset` asks whether to apply the changes. Without a terminal and without `-y`, the default progress mode answers well:

```
$ dagger call my-function
Error: interactive prompts are unavailable in report mode; pass -y/--auto-apply to apply changes without prompting
```

With an explicit progress mode, which is what CI scripts pass, the prompt is attempted anyway, and the error says nothing about the changes or about the flag:

```
$ dagger --progress plain call my-function
Error: huh: could not open a new TTY: open /dev/tty: no such device or address
```

| Flag | Result without a TTY |
| --- | --- |
| none | Hint naming `-y` / `--auto-apply` |
| `--progress plain` | `huh: could not open a new TTY` |
| `--progress logs` | `huh: could not open a new TTY` |
| `--progress dots` | `huh: could not open a new TTY` |
| `--silent` | `huh: could not open a new TTY` |

Same on v1.0.0-beta.31 and on `main`. On macOS the message ends with `device not configured`. The same call with `-y` works in every mode.

### Steps to reproduce

1. Write a function that returns a non-empty `Changeset`.
2. Call it with `--progress plain` and without `-y` from a process that has no controlling terminal: a CI step, a cron job, `docker exec` without `-t`, or `ssh host '…'` without `-t`. Redirecting the output of an interactive shell is not enough, since `/dev/tty` is still there.

### Expected

Every progress mode fails with the hint that the default mode already prints.
