# Feedback on the published-libraries preview (dagger/php-sdk#53), tested on a migrated module

| | |
| --- | --- |
| Repository | dagger/php-sdk, as a comment on #53, or a reply to the Discord message |
| Kind | Feedback on a draft pull request |
| Existing report | The PR lists the `dev-main` refresh as a known limitation. Nothing found on CI, nor on a checkout without `sdk/` |
| Tested with | Dagger v1.0.0-beta.31 (04ffbcb4) and `main` at 2511e7ae, php-sdk `dev/php-sdk-use-published-libs` at 1ef2183, compared with `main` at 785f05f (v1.4.1), macOS arm64, on 2026-12-08 |

---

### What I tested

The preview on a real module: the CI module of sensiolabs/GotenbergBundle, migrated from 0.x, with seven checks, two generators and a test matrix of 14 PHP and Symfony combinations. I switched with `dagger module update dagger-php-sdk@dev/php-sdk-use-published-libs`, then ran `dagger generate -y`.

### What works

- **Size.** `.dagger/sdk` goes from 215 files and 18,876 lines to 8 files and 591 lines. The whole module folder goes from 227 tracked files to 20. On a fresh `dagger module init php`, I get 222 files and 21,762 lines on `main`, 15 files and 3,043 lines on the preview.
- **The switch.** No manual edit: generation added the three requirements to `composer.json` and removed the library from `sdk/`.
- **Behaviour.** The module's functions behave the same. The seven checks pass, the generators report nothing stale, and the 14 PHPUnit runs of the matrix pass in one engine. On GitHub-hosted runners with beta.31, the whole CI passed on its first run.
- **On `main`.** The module generated with beta.31 loads, regenerates to no change and passes its checks on an engine built from dagger/dagger `main`, which reports v1.0.0-beta.32.

### What does not change: `sdk/` still has to be committed

A checkout without `sdk/` cannot load the module, and nothing recreates it:

```
resolve module entrypoint source "./sdk/entrypoint": failed to make directory content hashed: stat .dagger/sdk/entrypoint: no such file or directory
```

- `dagger generate -y` prints `no changes to apply` and exits 0.
- `dagger generate -y --require-load` fails with the error above.
- `dagger call dagger-php-sdk mod --path .dagger generate` fails the same way.
- With `sdk/` on disk but listed in the module's `.gitignore`, the module does not load either.

So the commit is much smaller, but the eight files stay in Git.

### A note on the known limitation: the stale check in CI

The PR lists the `dev-main` refresh as a limitation. In CI it should show as a failing `dagger-php-sdk/generate/stale` on the first run after each publish of `dagger/dagger` or `dagger/clients-core`, with no change in the repository: a GitHub-hosted runner starts a cold engine in every job, so the Composer step is never replayed from cache.

I could only simulate it, since `dev-main` has not moved since 2026-12-03. With `dagger/dagger` pinned one commit back in `composer.lock` (046d54f instead of 5988c77), the check fails on beta.31 and on `main`:

```
! generated files are not up to date
diff --git a/.dagger/composer.lock b/.dagger/composer.lock
-                "reference": "046d54f18784459263ede09a3b8f3082f5f3184c",
+                "reference": "5988c77d37eb3a506037b6b3eaa6d4ddaefd3dd6",
```

A released version constraint at beta.32 should end it.
