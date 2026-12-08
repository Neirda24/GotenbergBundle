# The `check` input drops its value and always runs a bare `dagger check`

| | |
| --- | --- |
| Repository | dagger/dagger-for-github |
| Kind | Bug, or documentation mismatch |
| Existing report | None found on 2026-11-23 |
| Checked against | dagger/dagger-for-github v8.4.1 (27b130b), by reading `action.yml`; not run |

---

### What happened

The README documents the `check` input as "Arguments to pass to CLI (Alias for args with verb:check)". `action.yml` does the opposite: it uses the input as a switch and throws its value away.

```bash
elif [[ -n "$check" ]]; then
  verb="check"
  # check input is used as a trigger; don't pass glob patterns as args
  check=""
```

So this step runs every check of the workspace, not the one it names:

```yaml
- uses: dagger/dagger-for-github@v8.4.1
  with:
    check: '--check phpstan'
```

### Expected

Either the value reaches the command line, as the README says, or the README describes the input as a switch and points to `verb: check` with `args` for a selection.
