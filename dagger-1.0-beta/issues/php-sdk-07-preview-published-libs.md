# Feedback on the published-libraries preview (dagger/php-sdk#53), tested on a migrated module

| | |
| --- | --- |
| Repository | dagger/php-sdk, as a comment on #53, or a reply to the Discord message |
| Kind | Feedback on a draft pull request |
| Existing report | The PR lists the `dev-main` refresh as a known limitation. Nothing found on CI, nor on a checkout without `sdk/` |
| Tested with | Dagger v1.0.0-beta.31 (04ffbcb4), php-sdk `dev/php-sdk-use-published-libs` at 1ef2183, compared with `main` at 785f05f (v1.4.1), macOS arm64, on 2026-12-08 |

---

### What I tested

The preview on a real module: the CI module of sensiolabs/GotenbergBundle, migrated from 0.x, with seven checks, two generators and a test matrix of 14 PHP and Symfony combinations. I switched with `dagger module update dagger-php-sdk@dev/php-sdk-use-published-libs`, then ran `dagger generate -y`.

### What works

- **Size.** `.dagger/sdk` goes from 215 files and 18,870 lines to 8 files and 585 lines. The whole module folder goes from 227 tracked files to 20. On a fresh `dagger module init php`, I get 222 files and 21,760 lines on `main`, 15 files and 3,041 lines on the preview, which matches your numbers.
- **The switch.** No manual edit: generation added the three requirements to `composer.json` and removed the library from `sdk/`.
- **Behaviour.** The module's functions behave the same. The checks that passed before still pass, the generators report nothing stale, and the 14 PHPUnit runs of the matrix pass in one engine in 31 s.

### What does not change: `sdk/` still has to be committed

A checkout without `sdk/` cannot load the module, and nothing recreates it:

```
resolve module entrypoint source "./sdk/entrypoint": failed to make directory content hashed: stat .dagger/sdk/entrypoint: no such file or directory
```

- `dagger generate -y` prints `no changes to apply` and exits 0.
- `dagger generate -y --require-load` fails with the error above.
- `dagger call dagger-php-sdk mod --path .dagger generate` fails the same way.
- With `sdk/` on disk but listed in the module's `.gitignore`, the module does not load either, and generation adds `!/sdk/` back.

So the commit is much smaller, but the eight files stay in Git.

### One thing to watch before beta.32: the stale check in CI

`dagger-php-sdk/generate/stale` fails as soon as `dev-main` moves. I pinned `dagger/dagger` in `composer.lock` one commit back (046d54f instead of 5988c77) and ran the check:

```
! generated files are not up to date
diff --git a/.dagger/composer.lock b/.dagger/composer.lock
-                "reference": "046d54f18784459263ede09a3b8f3082f5f3184c",
+                "reference": "5988c77d37eb3a506037b6b3eaa6d4ddaefd3dd6",
```

On a warm local engine the Composer step is replayed from cache, so the check passes. On a GitHub-hosted runner the engine is cold in every job, so the check fails on the first run after each publish of the library, with no change in the repository. The PR lists the refresh as a limitation; its effect on CI is worth a line there. A released version constraint at beta.32 should end it.
