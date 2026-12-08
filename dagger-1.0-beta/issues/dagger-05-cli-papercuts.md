# CLI papercuts met while setting up and migrating a PHP module on 1.0 beta

| | |
| --- | --- |
| Repository | dagger/dagger |
| Kind | Small UX issues, grouped. Each could be its own issue |
| Existing report | None found on 2026-12-08 |
| Tested with | Dagger `main` at 2511e7ae, php-sdk v1.4.1 (785f05f), on 2026-12-08. First seen on v1.0.0-beta.28 |

---

Each item gives the command, what it printed, and what would have helped.

### 1. `dagger module init <sdk> --name X` does not make the module main, and does not say so

`dagger module init php --name gotenberg-bundle -y` creates `.dagger/modules/gotenberg-bundle/` and ends with `Automatically installed module "gotenberg-bundle".` Because `--name` is given, the module is not selected as main, so `dagger call phpstan` fails and every call needs `dagger call gotenberg-bundle phpstan`. The output does not mention it.

Would help: naming a module should not decide whether it becomes main. At least, print "not selected as main".

### 2. Replacing the SDK module is a dead end

- `dagger module install dagger.io/sdk/php@main`, when an SDK module is already installed, refuses with `SDK "php" is already provided by module X` and suggests nothing.
- `dagger module uninstall X` then also deletes the `[sdks.php.scopes.*]` tables.
- `dagger sdk scope …` only edits an existing scope (`no SDK scope exists at path ".dagger"`), so the scope has to be written back by hand.

Would help: the refusal points to `dagger module update X@<ref>`, which keeps the name and the scopes.

### 3. `dagger module version` has no answer for a module installed without a ref

It answers `module "php-sdk" has no explicit version request`. The lockfile knows which tag was resolved (v1.4.1 here).

Would help: print the resolved ref.
