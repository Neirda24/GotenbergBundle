# The `check` input drops its value and always runs a bare `dagger check`

| | |
| --- | --- |
| Repository | dagger/dagger-for-github |
| Kind | Bug, or documentation mismatch |
| Existing report | None found on 2026-12-08. Related: dagger/dagger-for-github#199 (closed), which added the `check` verb |
| Checked against | dagger/dagger-for-github v8.4.1 (27b130b) and `main` (3b42db0), by reading `action.yml` on 2026-12-08; not run |

---

### What happened

The README documents the `check` input as "Arguments to pass to CLI (Alias for args with verb:check)", and `action.yml` describes it as "Function and arguments for dagger check". The script does the opposite: it uses the input as a switch and throws its value away.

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

The README's own example, `check: "**"`, has its value dropped the same way.

### Expected

Either the value reaches the command line, as the README says, or the README describes the input as a switch and points to `verb: check` with `args` for a selection.
