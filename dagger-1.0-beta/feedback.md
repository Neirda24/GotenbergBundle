# Dagger 1.0 beta.28 + PHP SDK — test feedback

Nov 23, 2026 · Adrien Roches

First round, morning of 2026-11-23: on v1.0.0-beta.28, no published php-sdk ref could create or generate a PHP module, because its dependency sdk-helpers v1.0.9 no longer compiled under the engine's Dang. [dagger/php-sdk#48](https://github.com/dagger/php-sdk/pull/48) fixed it and shipped as php-sdk v1.1.0 the same day. In the rerun, both paths reach running functions. Three things still block or mislead: an ignored `composer.lock` breaks every `dagger generate`, the README's `#[Check]` example does not load on a 1.0 module, and a source change has no effect until the next `dagger generate`.

A third round ported the project's GitHub CI to beta.28: it runs, and it surfaced a dev-branch default in the PHP template that makes the generated `composer.lock` drift (see [Porting the CI](#porting-the-ci)).

## Setup

| Item | Value |
| --- | --- |
| CLI and engine | `dagger` v1.0.0-beta.28 (856a3dac), engine container `dagger-engine-v1.0.0-beta.28` on Docker, macOS arm64 |
| PHP SDK | `dagger.io/sdk/php@main` = github.com/dagger/php-sdk 5d28e2d, tag v1.1.0 (2026-11-23, merges #48). The first round used d07134e (2026-11-16, parity with v1.0.0-beta.27), and `dagger.io/sdk/php` without a ref resolved to v1.0.0. It now resolves to v1.1.0. |
| Project | [sensiolabs/GotenbergBundle](https://github.com/sensiolabs/GotenbergBundle) at 1.x (b8aaefb): a Symfony bundle with Composer, PHPUnit, PHPStan and PHP-CS-Fixer |
| Existing module | 0.x PHP module: `dagger.json` with engineVersion v0.21.7, `"source": ".dagger"`, SDK `php`, include `!.dagger/sdk` and `!.dagger/vendor`, 7 functions |

Path 1 starts from that repo with `dagger.json` and `.dagger/` removed. Path 2 starts from the repo as it is.

## Blocker, fixed in v1.1.0: sdk-helpers no longer compiled on beta.28

Up to v1.1.0, every php-sdk ref depended on `github.com/dagger/sdk-helpers@v1.0.9`. Its `main.dang` failed to type-check on the beta.28 engine at lines 147, 683 and 706:

```
Error: a type pattern is the non-null type its arm binds: write `error: Error! =>`
  --> /tmp/dagger-mount…/main.dang:147:14
 147 |       error: Error => raise "load dang.toml: " + error.message
```

The dependency loads lazily, so `dagger check -l` and `dagger generate -l` still list the php-sdk entries. The failure only shows when `PhpSDK.generateScope` reaches `sdkHelpers`. Every `dagger module init php` and every `dagger generate` that moves a module to the generated entrypoint hits it.

- Fixed: [dagger/php-sdk#48](https://github.com/dagger/php-sdk/pull/48) bumps sdk-helpers to v1.0.11, which pins `dang = "2.1"`. It was merged on 2026-11-23 and tagged v1.1.0. sdk-helpers main still has the `error: Error =>` syntax, so the pin is what fixes it.
- Ask: a CI job that generates a module with php-sdk on the latest beta engine would catch the next break before users do.
- Error UX: the message names `/tmp/dagger-mount…/main.dang`, not the module. Only `--progress plain` shows `sdkHelpers ERROR` in the trace. Prefixing compile errors with the module's source and ref would save the search.

## Path 1: first setup

In the first round, a newcomer following the CLI's own hints stopped at step 5. Steps 8 onwards rerun the path on php-sdk v1.1.0: the module gets created and all three roles run, after two fixes nothing points to (steps 12 and 13).

| # | Command | What happened | What would help |
| --- | --- | --- | --- |
| 1 | `dagger init` | 0.6 s. Creates an empty `dagger.toml` and suggests `dagger module recommend`, then `dagger cloud checks on`. | Works. Nit: the trace says "downloading … 28 B" while the file is 0 bytes. |
| 2 | `dagger module recommend` | Prints nothing on a repo with `composer.json`, `phpunit.xml` and `phpstan.dist.neon`: no recommendation, no "nothing found" line. | Recommend `dagger.io/sdk/php` when a `composer.json` is present. Otherwise, say nothing was found and point to `dagger module search`. |
| 3 | `dagger module search php` | Lists `dagger.io/sdk/php`, "Official Dagger SDK for PHP", with the hint `dagger install <SOURCE>`. | Works. |
| 4 | `dagger install dagger.io/sdk/php` | Installs module `php-sdk` at tag v1.0.0, 51 commits behind main. | Resolved: since v1.1.0 the default is current (step 8). Tagging main more often would keep it that way. |
| 5 | `dagger module init php --name gotenberg-bundle -y` | Fails with the sdk-helpers Dang error above. | Fixed in v1.1.0 (step 9). |
| 6 | `dagger module update php-sdk@main`, then step 5 again | The update is smooth: name and settings are kept. `module init` fails the same way. | Fixed in v1.1.0 (step 9). |
| 7 | `dagger module update php-sdk@bump-sdk-helpers` (the PR's branch lives on a fork) | "repository does not contain ref" prints before `Updating "php-sdk": main -> bump-sdk-helpers`. `dagger.toml` is rightly left unchanged. | Print the error after the intent line, or drop that line when the update fails. |
| 8 | `dagger install dagger.io/sdk/php` on an empty `dagger.toml`, then `dagger module update php-sdk@main` | Resolves to v1.1.0, which is main. The update prints `Updating "php-sdk": (default) -> main.` | Works. |
| 9 | `dagger module init php --name gotenberg-bundle -y` | Creates `.dagger/modules/gotenberg-bundle/` (243 files). The template takes a `Workspace` and uses `core()`. Because `--name` is given, the module is not made main, so every call needs `dagger call gotenberg-bundle …`. | Works. Naming a module should not decide whether it becomes main; at least, say "not selected as main" in the output. |
| 10 | Edit `src/GotenbergBundle.php`, then `dagger functions` and `dagger check -l` | Still the template's two functions, none of the new ones. The generated entrypoint is a snapshot of the sources at the last `dagger generate`, and nothing says so. | Warn when the sources changed since the last generation. The `stale` check catches it, but only inside `dagger check`. |
| 11 | `dagger check php-sdk:stale` | "no checks matched pattern". What works is `--php-sdk --check stale`, or the `dag://?check=php-sdk/generate/stale` link. | Accept `module:check`, or name the right syntax in the error. |
| 12 | `dagger generate -y` | Fails in `composer update --with-all-dependencies --minimal-changes dagger/dagger`: "Cannot update only a partial set of packages without a lock file present". The repo's root `.gitignore` has an unanchored `composer.lock`, as most PHP libraries do, so the module's lock never reaches the engine. `module init` succeeded; only the next generation fails. | Append `!/composer.lock` to the module's `.gitignore`, as generation already does with `!/sdk/`. Tested: that line alone fixes it, with the root rule left as it is. Otherwise, name the ignore rule in the error. |
| 13 | Two `#[Check]` functions returning `Container`, as in the README example, then `dagger generate -y` | Generation passes, then the module does not load: `check GotenbergBundle.phpstan must return Void`. The engine requires `void` for checks on modules at v1.0.0 or later (`core/module.go`). After the fix, the CLI's "could not load before this run's changes; loads with them applied" is clear. | Fix the README's role table and example, and have generation reject a non-void check with the engine's message. |
| 14 | Checks as `void` with `->sync()`, a `#[Generate]` returning a `Changeset`, an `#[Up]` returning a `Service`; then `dagger check`, `dagger generate -l`, `dagger up --service gotenberg` | All three roles list and run. Each generator gets its own staleness check. `dagger up` forwards port 3000 and `/health` answers. Failures end with a "RUN LOCALLY" list of `dag://` links. The two failing checks failed on the project's own config, not on Dagger. | Works. Nit: the CHECK column of `check -l` prints `stale` for every generator's staleness check, which is ambiguous; the link `gotenberg-bundle/fix-coding-standards/stale` is not. |

## Path 2: upgrade from 0.x

The default upgrade works and keeps the module on the built-in PHP runtime. Moving to php-sdk main refuses the 0.x layout, and the manual fix silently changes what `#[DefaultPath('.')]` reads. On v1.1.0 the rest goes through once two fixes are known: un-ignore `composer.lock`, and switch to `#[DefaultPath('/')]`.

| # | Command | What happened | What would help |
| --- | --- | --- | --- |
| 1 | Any 0.x command (`dagger functions`, `dagger call matrix`) | Works unchanged and prints "Run 'dagger workspace migrate' when ready" with a docs link (redirects to /migrate-to-v1/). It also writes an untracked `dagger.lock` before any migration. | Clear hint. Do not write a lockfile until the user migrates, or say that one was written. |
| 2 | `dagger workspace migrate --no-apply` | Shows only line counts per file (`dagger.toml +12`, `dagger.json -12`…), not the content. | Show the diff, or add a `--diff` flag. |
| 3 | `dagger workspace migrate -y` | Writes `dagger.toml` with `main = true` and the SDK as module `dagger-php-sdk` = `github.com/dagger/php-sdk`, no ref, so v1.0.0. `dagger-module.toml` keeps `source = ".dagger"`, `[runtime] source = "php"` and `include = ["!.dagger/sdk", …]`. `/sdk` leaves `.dagger/.gitignore`. The scope gets no `name`. Next-step hint: `dagger module recommend`, `dagger cloud checks on`. | One name and source for the SDK module: `dagger install dagger.io/sdk/php` calls it `php-sdk`. Committing `.dagger/sdk` while `include` excludes it is contradictory. After a migration, the hint should be `dagger generate -y`, as the docs say. |
| 4 | `dagger generate -y`, then `dagger check` (php-sdk v1.0.0) | Generates `.dagger/sdk` (285 files). The stale check passes and all 7 functions still run. | Works. |
| 5 | `dagger module update dagger-php-sdk@main`, then `dagger generate -y` | Refused: "module at . is on the PHP runtime, which this SDK no longer generates, and cannot move to the generated entrypoint: its source is .dagger". | `source = ".dagger"` is the layout 0.x `dagger init --sdk=php` created and `workspace migrate` keeps, so most PHP modules will hit this. The migration could move the manifest itself. |
| 6 | `dagger module migrate .` | "No migration needed." | Offer that move here. |
| 7 | Manual move from the php-sdk README: `dagger-module.toml` into `.dagger/` without `source` and `include`. In `dagger.toml`, module source `.dagger` and scope key `".dagger"`. | `dagger generate` passes the layout checks, then failed on the sdk-helpers blocker in the first round (rerun: step 9). The module still runs on the built-in runtime. | The README says updating `dagger.toml` after this move is not covered. A CLI command, or that paragraph, would close the gap. |
| 8 | Same state, `dagger call matrix` | `#[DefaultPath('.')]` now resolves to `.dagger/` instead of the repo root. Functions run without error but read the wrong files: `matrix` read `.dagger/composer.json`, checked by editing the root `composer.json`. | Warn when a move changes what relative default paths point to, and document the fix: `#[DefaultPath('/')]` (step 13). |
| 9 | `dagger lock update` | Moves `@main` from d07134e to 5d28e2d and adds v1.1.0. The v1.0.0 entries stay. | Works. See the lockfile papercut. |
| 10 | `dagger generate -y` | Same failure as Path 1, step 12. The 0.x runtime never needed a committed `composer.lock`, and the root `.gitignore` drops the one generation writes. | Same ask. For an upgrade, it is the first thing that breaks after the move. |
| 11 | `!/composer.lock` in `.dagger/.gitignore`, `dagger generate -y`, then `dagger call matrix` | Generates. All 7 functions run on the entrypoint, `dag()` included. `matrix` still reads `.dagger/` (step 8). | Works. |
| 12 | `#[DefaultPath('.')]` to `#[DefaultPath('/')]`, then `dagger call matrix` before regenerating | Still reads `.dagger/`: default paths are in the generated entrypoint too. | As in Path 1, step 10. |
| 13 | `dagger generate -y`, the same call, and a throwaway function that lists the source | `'/'` is the workspace root, and `#[Ignore]` still applies. | Works. Worth one line in the README's migration section. |
| 14 | `dag()` to `core()` in the 5 source files, `dagger generate -y`, then `dagger call test --php-version 8.4 --symfony-version '7.4.*' phpunit` | A mechanical swap. PHPUnit runs: 1638 tests OK. | Works. |

## Porting the CI

With the module migrated (Path 2), the GitHub workflows only needed `version: '1.0.0-beta.28'` in dagger-for-github v8.4.1, where they had `latest`. `latest` installs 0.21.12, which does not read `dagger.toml`. Replayed locally on a fresh engine with an empty cache, every CI command passes: PHP-CS-Fixer, PHPStan, Composer dependency analysis, docs generation with `--auto-apply` (no diff), URL validation, and the 17 matrix rows (1638 PHPUnit tests each). The 0.x invocations still work: `--silent` and `--auto-apply` before `call`, and `--progress=logs`.

- **`dagger develop` is gone.** It now fails with "unknown command or file "develop" for "dagger"". Every 0.x contributor guide tells people to run it, ours included. Naming `dagger generate` in that error would send them the right way.
- **A Changeset without a TTY.** `dagger call ci autofix` returns a Changeset. Run from a script without `-y`, it fails with "huh: could not open a new TTY: open /dev/tty: device not configured". Without a TTY, printing the patch or asking for `--auto-apply` would help.
- **Nested checks.** A `#[Check]` or `#[Generate]` on an object reached through a zero-argument function is found, and runs as `gotenberg-bundle/probe/nested`. `dagger check -l` lists it as `nested` only, and `--check probe` or `--check 'probe/*'` select nothing. Listing the path and accepting a prefix would let users run a group.
- **The lock grows on use.** The lockfile pins an image the first time a function pulls it: php:8.1 to 8.6, node and zizmor appeared only after the matrix and the CI checks ran. A lock committed after a partial local run pins only part of the CI. The lockfile docs could say so.
- **No cache for ephemeral runners.** `_EXPERIMENTAL_DAGGER_CACHE_CONFIG` has been ignored since v0.21.0, and the 1.0 self-hosting page advises against engines on ephemeral machines. An open-source project on GitHub-hosted runners therefore gets a cold engine for every job: 23 per push here. Ask: is there an open-source offer for Cloud engines or Cloud Checks?
- **dagger-for-github.** Its `check` input ignores its value and runs a bare `dagger check`, so a filter needs `verb: check` with `args`. The PHP SDK reference in the 1.0 docs still shows `dagger/dagger-for-github@v6`.
- **The template pulls dev branches.** `dagger module init php` writes `"minimum-stability": "dev"` without `prefer-stable`, and the migrated module had the same. About 30 dependencies then resolve to dev branches (`symfony/console` 7.4.x-dev, `guzzlehttp/guzzle` 8.7.x-dev…). Every upstream commit changes the regenerated `composer.lock`, so `php-sdk/generate/stale` failed here with no change in the repo. `"prefer-stable": true` fixes it: only `dagger/dagger` stays on `dev-main`. Ask: set it in the template, since `*@dev` on `dagger/dagger` is enough.
- **The `.gitignore` rules must stay in order.** Generation appends `!/sdk/` and `!/sdk/**` again whenever a rule other than a `vendor/` one follows them (here `!/composer.lock`, the workaround from Path 1, step 12), and the stale check fails until the duplicates are committed. The README's Git section documents that order, so this is not a bug: `!/composer.lock` goes before them. It is one more reason for generation to write that rule itself.
- **Out of memory, handled better.** `tests-matrix all` runs 17 PHPUnit and PHPStan pairs at once through Amp, and runs out of memory on a 16 GB Docker VM on both versions. On 0.21.12 the engine itself is killed (exit 137, then "http2: frame too large" on cleanup). On beta.28 the engine survives and the error says "the kernel's OOM killer killed a process".
- **A checkout without `sdk/` cannot rebuild it.** The first reaction of a PHP maintainer to the migration commit (215 generated files, 21,000 lines) is that it goes against years of practice: `vendor/` is never committed. Tested on a clone, there is no other working setup. With `sdk/` ignored by the module's `.gitignore`, the module does not load ("resolve module entrypoint source "./sdk/entrypoint""). With `sdk/` absent, as a CI checkout would have it, `dagger generate -y`, `dagger generate --php-sdk -y` and `dagger call dagger-php-sdk mod --path .dagger generate` all fail to load the workspace and write nothing. Only an untracked `sdk/` listed in `.git/info/exclude` works, because the engine does not read that file. Asks: let the SDK generator run when the module it generates cannot load yet, and say in the README why `sdk/` is committed.
- **The PHP SDK generator reports OK and writes nothing.** In that same state, `dagger generate -y` skips the module that cannot load, prints `✔ dag://?generator=dagger-php-sdk/generate OK`, then `no changes to apply`, and exits 0. The exit code is by design ([dagger/dagger#13575](https://github.com/dagger/dagger/pull/13575); `--require-load` makes it fail). The gap is in the generator, which does not recreate the missing `sdk/`.
- **dagger-for-github v8.4.1 fails on its second use in a job.** When a `dagger` binary is already installed, the action probes it with `dagger --silent version`. beta.28 answers `flag --silent is not supported by command "dagger version"`, and the step fails. Seen on GitHub's runners. Workaround: use the action once to install, then call `dagger` in plain `run` steps.
- **The roles work well in CI.** With `#[Check]` on four functions and `#[Generate]` on two, one `dagger check` step replaced four jobs. On a GitHub-hosted runner, the job takes about 60 s where the four took 219 s in total. The generators' staleness checks replaced the docs check and the code-style check, with the diff in the error.
- **dagger-for-github needs a new version probe.** Beyond the refused flag, `dagger version` changed format: one line on 0.21 (`dagger v0.21.12 (image://…) darwin/arm64/v8`), five `key: value` lines on 1.0. The action's `cut --fields 2 --delimiter ' '` only reads the first.
- **A help command writes a lockfile.** In a 0.x project that is not migrated, `dagger generate --help` and `dagger check -l` write an untracked `dagger.lock`. `dagger version` does not.
- **The whole test matrix runs in one engine, from PHP.** A `phpunit-matrix` function builds the 17 PHP and Symfony combinations as lazy containers, merges their result directories and calls `sync()` once, so the engine runs them in parallel. On a cold local engine: 47 s for the 17 rows, 2.3 GiB of engine memory at peak. On GitHub-hosted runners, one job replaced 17 jobs of about 50 s each: a push went from 20 jobs and 16 min 24 of runner time to 3 jobs and about 4 min 30, for 15 to 35 s more waiting. Two runs: the matrix step took 119 s, then 109 s. Each row writes its output and exit code to files, so a failing row does not hide the others. One trap: passing a `Directory` as an argument resolves its image, so an image that does not exist throws at `withDirectory()`, before any `sync()`.
- **The published-libraries preview shrinks `sdk/` from 215 files to 8.** Tested on 2026-12-08 with beta.31 and [dagger/php-sdk#53](https://github.com/dagger/php-sdk/pull/53): `dagger module update dagger-php-sdk@dev/php-sdk-use-published-libs`, then `dagger generate -y`, with no manual edit. `.dagger/sdk` goes from 18,870 lines to 585, and the module behaves the same. Two limits remain. A checkout without `sdk/` still cannot load the module nor regenerate it, so the eight files stay in Git. And `dagger-php-sdk/generate/stale` fails as soon as `dev-main` moves: on a GitHub-hosted runner the engine is cold in every job, so Composer takes the newest commit and the lock no longer matches. Simulated locally by pinning the lock one commit back. On GitHub the preview passed on its first run, the day the files were generated: the seven checks, 14 PHPUnit runs and 4 PHPStan runs, on cold runners with beta.31.

## Other CLI papercuts

- **Swapping the SDK.** `dagger module install` refuses with "SDK "php" is already provided by module X" and suggests nothing. `dagger module uninstall X` then also deletes `[sdks.php.scopes.*]`, and `dagger sdk scope …` only edits an existing scope ("no SDK scope exists at path ."), so the scope has to be rewritten by hand. The refusal could point to `dagger module update X@<ref>`, which keeps the name and the scopes.
- **Lockfile.** `dagger lock update` refreshes digests but never drops entries nothing uses any more (beta.13 SDK, php-sdk v1.0.0 after the switch to main). Deleting `dagger.lock` and letting the next command rebuild it gives a clean file. A prune, in `update` or its own command, would help.
- **`dagger module version`** fails with "has no explicit version request" on a module installed without a ref. Printing the ref resolved in the lock (v1.0.0) would answer the question.
- **Unrelated trace error.** Every failing php-sdk check or generator also shows `JSONValue.asString: json: cannot unmarshal object into Go value of type string`.
- **Warning noise.** Every command prints `WARN failed to open git repository err="branch config: invalid merge"` in this repo. Cause: one local branch, created by `gh pr checkout`, has `merge = refs/pull/283/head`, which git accepts and go-git rejects. Confirmed on a clone: the warning appears with that entry and goes away without it. Already reported: [dagger/dagger#12953](https://github.com/dagger/dagger/issues/12953) (closed), [dagger/dagger#14352](https://github.com/dagger/dagger/issues/14352) (open), [go-git#530](https://github.com/go-git/go-git/issues/530). A `dagger.toml` from the beta.13 migration (`entrypoint = true`) prints its deprecation warning two or three times per command.

## Docs gaps

[Migrate to v1](https://docs.dagger.io/migrate-to-v1/) gives the right sequence: `dagger workspace migrate`, then `dagger generate -y`, then commit. What a PHP user still has to discover alone:

- The page never mentions PHP, nor which SDK ref to install. Its example keeps a module with `source = ".dagger"` and a built-in runtime, without saying that the SDK module may later refuse that layout.
- It does not mention the generated entrypoint. It covers `defaultPath` only for toolchains (`legacy-default-path = true`), not the change of meaning when a manifest moves.
- The [php-sdk README](https://github.com/dagger/php-sdk#migrate-from-the-built-in-php-runtime) describes moving the manifest into `.dagger/`, but leaves the `dagger.toml` update uncovered. It mentions neither the `DefaultPath` side effect nor its fix, `#[DefaultPath('/')]`.
- The README's [function roles](https://github.com/dagger/php-sdk#function-roles) table and example give `Container` as a `#[Check]` return type. On a module at engine v1.0.0 or later, the engine rejects it (Path 1, step 13).
- The README says to commit `composer.lock`, and warns that an ignore rule above the module still applies, but generation only works around such rules for `sdk/`. PHP libraries usually ignore `composer.lock` at the root (Path 1, step 12).
- Nothing says that the generated entrypoint holds the function signatures and default paths, so a source change needs `dagger generate` before `dagger call` sees it (Path 1, step 10).

## Not tested yet

Not covered: the `#[Agent]` role (it needs an LLM provider) and `dagger cloud checks on`. The CI port also passes on GitHub's hosted runners, in pull requests on a fork.
