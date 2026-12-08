# A function that returns a Changeset fails without a TTY: `huh: could not open a new TTY`

| | |
| --- | --- |
| Repository | dagger/dagger |
| Kind | Bug |
| Existing report | None found on 2026-11-23 |
| Tested with | Dagger v1.0.0-beta.28 (856a3dac), macOS arm64 |

---

### What happened

`dagger call` on a function that returns a `Changeset` asks whether to apply the changes. Run from a script, without a terminal and without `-y`, the prompt cannot open and the command fails with an error that says nothing about the changes or about the flag:

```
$ dagger --silent call ci autofix
Error: huh: could not open a new TTY: open /dev/tty: device not configured
```

That is the output in a process with no controlling terminal. The same call with `-y` (`--auto-apply`) works.

### Steps to reproduce

1. Write a function that returns a non-empty `Changeset`.
2. Call it with `--silent` and without `-y` from a process that has no controlling terminal: a CI step, a cron job, or `ssh host 'dagger --silent call my-function'` without `-t`. Redirecting the output of an interactive shell is not enough, since `/dev/tty` is still there.

### Expected

Without a TTY, the command does not try to prompt. It either prints the patch and exits, or fails with a message that names `-y` / `--auto-apply`.
