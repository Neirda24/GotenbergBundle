# Dagger 1.0 beta + PHP SDK — test feedback

Nov 23, 2026 · Adrien Roches

Tested on a real project, a Symfony bundle whose CI is a Dagger PHP module: a first setup, the upgrade of a 0.x module and the port of the GitHub CI. First round on 2026-11-23 with v1.0.0-beta.28 and php-sdk v1.1.0. Every point was run again on 2026-12-08, on v1.0.0-beta.31 and on dagger/dagger `main`, with php-sdk v1.4.1. What was fixed in between, or turned out to be by design, is out of the lists and summed up at the end.

The module works, and the CI is lighter on 1.0: with the roles and one engine for the whole test matrix, a push went from 23 jobs to 3. Five things still block or mislead a PHP user:

1. An ignored `composer.lock` breaks the first `dagger check` and every `dagger generate`.
2. The documented upgrade of a 0.x PHP module stops at its second command.
3. The module template pulls dev branches, so the staleness check fails over time.
4. A checkout without the generated `sdk/` cannot rebuild it, so it has to be committed.
5. The engine serves the old content of a regenerated file that kept its size and date.

## Setup

| Item | Value |
| --- | --- |
| CLI and engine | `dagger` v1.0.0-beta.31 (04ffbcb4) on macOS arm64, and a CLI and engine built from dagger/dagger `main` at 2511e7ae, 982 commits later, which reports v1.0.0-beta.32. First round: v1.0.0-beta.28 (856a3dac) |
| PHP SDK | github.com/dagger/php-sdk v1.4.1 (785f05f), which `dagger.io/sdk/php` resolves to. First round: v1.1.0 (5d28e2d). Preview: `dev/php-sdk-use-published-libs` at 1ef2183 |
| Project | [sensiolabs/GotenbergBundle](https://github.com/sensiolabs/GotenbergBundle) at 1.x: a Symfony bundle with Composer, PHPUnit, PHPStan and PHP-CS-Fixer |
| Existing module | 0.x PHP module: `dagger.json` with engineVersion v0.21.7, `"source": ".dagger"`, SDK `php` |

`main` cannot load a 0.x PHP module before beta.32 is tagged, because the built-in runtime resolves by a tag that does not exist yet. The upgrade was therefore rerun on beta.31 only.

## PHP SDK

- **An ignored `composer.lock` breaks the first `dagger check` and every `dagger generate`.** A PHP library ignores `composer.lock` at its root with an unanchored rule, which also hides the module's lock. `dagger module init php` succeeds, then `dagger check` fails in `composer update --with-all-dependencies --minimal-changes dagger/dagger`: "Cannot update only a partial set of packages without a lock file present". Nothing names the rule. Without that one root rule, the same steps pass. Workaround: `!/composer.lock` in the module's `.gitignore`, before the `!/sdk/` lines. Ask: have generation append that line, as it already does for `!/sdk/`.
- **The template pulls dev branches.** `dagger module init php` writes `"minimum-stability": "dev"` without `prefer-stable`, so 27 dependencies resolve to dev branches (`symfony/console` 7.4.x-dev, `guzzlehttp/guzzle` 8.7.x-dev…). Every upstream commit changes the regenerated `composer.lock`: `php-sdk/generate/stale` failed here a few hours after a clean generation, with no change in the repository. Fix: add `"prefer-stable": true`, delete the module's lock and regenerate. Only `dagger/dagger` then stays on a dev version. With the lock kept, `--minimal-changes` leaves 17. Ask: set `prefer-stable` in the template.
- **A checkout without `sdk/` cannot rebuild it.** The first reaction of a PHP maintainer to the migration commit (215 generated files, about 19,000 lines) is that it goes against years of practice: `vendor/` is never committed. There is no other working setup. With `sdk/` absent, as in a CI checkout, `dagger generate -y` skips the module that cannot load, prints `✔ dag://dagger-php-sdk/generate?… OK`, then `no changes to apply`, and exits 0. `--require-load` and `dagger call dagger-php-sdk mod --path .dagger generate` fail. None of them recreates the directory. With `sdk/` ignored by the module's `.gitignore`, the module does not load. Only an untracked `sdk/` listed in `.git/info/exclude` works, because the engine does not read that file. The exit code is by design; the gap is in the generator, which finds nothing to do. Asks: let the SDK generator run when the module it generates cannot load yet, and say in the README why `sdk/` is committed.
- **Migrating a 0.x module: the README does not describe the route that works.** Its numbered steps move `composer.json` and `src/` up into the module directory, which a library cannot do: it has its own there. The other route, moving `dagger-module.toml` into `.dagger/`, is named with "This README does not cover updating `dagger.toml` after such a move". That route has two traps. With the module's source changed and the scope key left as `"."`, `dagger generate -y` exits 0 and treats the repository root as a module: it edits the library's own `composer.json` and creates `sdk/` there. And `#[DefaultPath('.')]` now resolves to `.dagger/`: functions run and read the wrong files, until it becomes `#[DefaultPath('/')]` and the module is regenerated. Asks: describe that route, and refuse a scope whose directory has no manifest.
- **The README's `#[Check]` example does not load.** Its role table and its example return a `Container`. Generation passes, then the module fails with `check GotenbergBundle.lint must return Void`. Dagger's PHP reference page already says `void`. Ask: fix the README, and have generation reject such a check with the engine's message.
- **A source change needs `dagger generate`, and the README does not say so.** A new function, or a changed `#[DefaultPath]`, has no effect until the next generation, and nothing warns. Dagger's PHP reference page says it for functions. One sentence in the README's "Generated entrypoint" section would do.
- **The published-libraries preview shrinks `sdk/` from 215 files to 8.** Tested with [dagger/php-sdk#53](https://github.com/dagger/php-sdk/pull/53) on beta.31 and on `main`: `dagger module update dagger-php-sdk@dev/php-sdk-use-published-libs`, then `dagger generate -y`, with no manual edit. `.dagger/sdk` goes from 18,876 lines to 591, and the module behaves the same, on GitHub-hosted runners too. The eight files still have to be committed, for the reason above. The stale check should fail in CI after each publish of `dev-main`, a limitation the pull request lists. It is only simulated here, by pinning the lock one commit back.

## CLI and engine

- **The documented upgrade stops at its second command for a 0.x PHP module.** `dagger workspace migrate -y` keeps `source = ".dagger"`, the layout 0.x `dagger init --sdk=php` created, and installs the SDK without a ref, so at v1.4.1. `dagger generate -y`, the next step of "Migrate to v1", is then refused: "module at . is on the PHP runtime, which this SDK no longer generates, and cannot move to the generated entrypoint: its source is .dagger". `dagger module migrate .` answers "No migration needed." The hint printed after the migration names `dagger module recommend` and `dagger cloud checks on`. Ask: the migration moves the manifest, or `module migrate` says what is left to do.
- **Stale content of a host file that kept its size and date.** After two generations in a row, `dagger-php-sdk/generate/stale` failed with a diff that did not match the file on disk. `dagger generate -y` writes some files dated 1980-01-02, and the engine does not see a change when size and mtime are the same. Without a module: write `AAAA` to a file and `touch -t 198001020000` it, read it with `dagger -m core api call host file --path probe.txt contents`, write `BBBB` with the same date, and the read still returns `AAAA`. `touch` on the file fixes it. Ask: compare content when size and mtime match, or give the files a changeset writes the current time.
- **A Changeset without a TTY.** Without a terminal and without `-y`, the default progress mode answers "interactive prompts are unavailable in report mode; pass -y/--auto-apply to apply changes without prompting". With `--progress plain`, `logs`, `dots` or `--silent`, which is what CI scripts pass, the same call fails with "huh: could not open a new TTY". Ask: the same hint in every mode.
- **`dagger develop` is gone.** It fails with "unknown command or file "develop" for "dagger"". Every 0.x contributor guide tells people to run it, ours included. `dagger update` has a stub that names its replacement; `develop` could name `dagger generate`.
- **The lockfile only grows.** `dagger lock update` refreshes digests and never drops entries nothing uses any more: deleting `dagger.lock` is the only way to a clean file. A rebuilt lock is partial until every function has run, since an image is pinned the first time a function pulls it, so a lock committed after a partial local run pins only part of the CI. And in a 0.x project that is not migrated, `dagger check -l`, `dagger generate --help` and `dagger call --help` write an untracked `dagger.lock`. Asks: a prune, a line in the lockfile docs, and no write from a `--help`.
- **Three papercuts.** `dagger module init php --name X` does not make the module main and does not say so, so every call needs `dagger call X …`. Replacing the SDK module is a dead end: `dagger module install` refuses with "SDK "php" is already provided by module X" and suggests nothing, `dagger module uninstall X` also deletes the `[sdks.php.scopes.*]` tables, and `dagger sdk scope` only edits an existing scope. The refusal could point to `dagger module update X@<ref>`. `dagger module version` answers "has no explicit version request" for a module installed without a ref, where the lock knows the tag.

## dagger-for-github

- **v8.4.1 fails on its second use in a job.** When a `dagger` binary is already installed, the action probes it with `dagger --silent version`. A 1.0 CLI answers `flag --silent is not supported by command "dagger version"`, and the step fails. Seen on GitHub's runners with beta.28; the probe fails the same way with beta.31 and `main`, and the action's `main` branch has the same line. Dropping the flag is not enough: `dagger version` prints five `key: value` lines on 1.0, where the action's `cut --fields 2 --delimiter ' '` expects the single line of 0.21. Workaround: use the action once to install, then call `dagger` in plain `run` steps.
- **Its `check` input drops its value.** Read in `action.yml`, not run: the input only switches the verb and its value is cleared, so `check: '--check phpstan'` runs every check. The README documents it as "Arguments to pass to CLI". A filter needs `verb: check` with `args`.

## Docs

- **[Migrate to v1](https://docs.dagger.io/migrate-to-v1/)** never mentions PHP, nor the generated entrypoint. Its example keeps `source = ".dagger"` without saying that an SDK may refuse it, its list of files to commit names Go files only, and it covers `defaultPath` for toolchains only.
- **SDK reference pages.** The CI example of the [PHP page](https://docs.dagger.io/reference/sdks/php) uses `actions/checkout@v4` and `dagger/dagger-for-github@v6`. The current majors are v7 and v8.
- **Module catalog.** In `dagger.io/modules.json`, the `docsUrl` of every SDK entry, such as `https://docs.dagger.io/reference/modules/sdk/php`, answers 404. The pages are under `/reference/sdks/`.
- **No page for CI on GitHub-hosted runners.** `_EXPERIMENTAL_DAGGER_CACHE_CONFIG` has been ignored since v0.21.0, and the self-hosting page advises against engines on ephemeral machines. An open-source project on GitHub-hosted runners therefore gets a cold engine in every job, and does not know what to expect. Questions: what is planned for ephemeral runners, now that a remote-cache client landed on `main` on 2026-12-07 without docs, and is there an open-source offer for Cloud engines or Cloud Checks?

## What works well

- **The roles in CI.** With `#[Check]` on four functions and `#[Generate]` on two, one `dagger check` step replaced four jobs: about 60 s on a GitHub-hosted runner, where the four took 219 s in total. The generators' staleness checks replaced the docs check and the code-style check, with the diff in the error.
- **The whole test matrix in one engine, from PHP.** A `phpunit-matrix` function builds the PHP and Symfony combinations as lazy containers, merges their result directories and calls `sync()` once, so the engine runs them in parallel. On GitHub-hosted runners, one job replaced 17 jobs of about 50 s each: a push went from 20 jobs and 16 min 24 of runner time to 3 jobs and about 4 min 30. Each row writes its output and exit code to files, so a failing row does not hide the others.
- **Out of memory, handled better.** 17 PHPUnit and PHPStan pairs at once run out of memory on a 16 GB Docker VM. On 0.21.12 the engine itself is killed. On 1.0 it survives, and the error says "the kernel's OOM killer killed a process".

## Fixed or dropped since the first round

| First-round finding | Status on 2026-12-08 |
| --- | --- |
| No PHP module could be created or generated: sdk-helpers no longer compiled on beta.28 | Fixed the same day in php-sdk v1.1.0 ([dagger/php-sdk#48](https://github.com/dagger/php-sdk/pull/48)), still good in v1.4.1. A CI job that generates a module on the latest beta engine would catch the next one |
| `dagger install dagger.io/sdk/php` installed v1.0.0, 51 commits behind `main` | Fixed: it installs v1.4.1 |
| `dagger check -l` printed only the end of a check's name | Fixed in beta.31: MODULE, NAME, DESCRIPTION and LINK columns |
| A group of nested checks could not be run by its prefix | By design: `--check` matches the end of the path, and `dagger check <prefix>` selects the group |
| `dagger module recommend` printed nothing on a PHP project | It prints "No recommendations.": the catalog has no PHP module |
| A `JSONValue.asString` error line under every failing PHP SDK check | Gone with php-sdk v1.4.1 |
| The PHP reference page described the built-in runtime | Rewritten on 2026-11-24 |
| The `.gitignore` rules of a module must stay in order | Documented in the php-sdk README |
| Warning `branch config: invalid merge` on every command | Already reported: [dagger/dagger#12953](https://github.com/dagger/dagger/issues/12953) (closed without a fix), [go-git#530](https://github.com/go-git/go-git/issues/530) (open) |

## Not tested

The `#[Agent]` role, which needs an LLM provider, and `dagger cloud checks on`. The `check` input of dagger-for-github was read, not run.
