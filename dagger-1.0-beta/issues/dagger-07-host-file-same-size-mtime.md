# The engine serves the old content of a host file whose size and mtime did not change, which `dagger generate -y` can produce

| | |
| --- | --- |
| Repository | dagger/dagger |
| Kind | Bug |
| Existing report | None found on 2026-12-08. dagger/dagger#15034 (open) is about cache keys of host directories, not this |
| Tested with | Dagger v1.0.0-beta.31 (04ffbcb4) and `main` at 2511e7ae, macOS arm64, on 2026-12-08 |

---

### What happened

A staleness check failed right after `dagger generate -y`, with a diff that did not match the file on disk: the check compared against the file's previous content.

Two things combine:

1. The engine does not see a change in a host file when its size and its modification time stay the same.
2. `dagger generate -y` writes some files with a fixed modification time, 1980-01-02 00:00 UTC. Two generations in a row give such a file the same mtime, and often the same size.

### Steps to reproduce, without a module

```
$ printf 'AAAA\n' > probe.txt && touch -t 198001020000 probe.txt
$ dagger -m core api call host file --path probe.txt contents
AAAA
$ printf 'BBBB\n' > probe.txt && touch -t 198001020000 probe.txt
$ dagger -m core api call host file --path probe.txt contents
AAAA
$ touch probe.txt
$ dagger -m core api call host file --path probe.txt contents
BBBB
```

### How it shows with a generator

With the PHP SDK module at v1.1.0, then at v1.4.1. The generated `sdk/src/Connection/version.php` is 76 bytes whichever version it names.

1. `rm .dagger/sdk/src/Connection/version.php`, then `dagger generate -y`: the file comes back with `'1.0.0-beta.27'`, dated 1980-01-02.
2. `dagger check dagger-php-sdk/generate/stale` passes.
3. `dagger module update dagger-php-sdk@main`, then `dagger generate -y`: the file now says `'1.0.0-beta.31'`, with the same size and the same date.
4. `dagger check dagger-php-sdk/generate/stale` fails, although the file on disk is the new one:

   ```
   ! generated files are not up to date
   -return '1.0.0-beta.27';
   +return '1.0.0-beta.31';
   ```

`touch` on the file makes the check pass. A fresh Git checkout hides the problem, since Git gives files the checkout time.

### Expected

Either the upload compares content when size and mtime match, or a changeset applied to the host gives the files it writes the current time.
