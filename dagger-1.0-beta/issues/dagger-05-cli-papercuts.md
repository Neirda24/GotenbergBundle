# CLI papercuts met while setting up and migrating a PHP module on 1.0 beta.28

| | |
| --- | --- |
| Repository | dagger/dagger |
| Kind | Small UX issues, grouped. Each could be its own issue |
| Existing report | None found on 2026-11-23, except for item 5 (see there) |
| Tested with | Dagger v1.0.0-beta.28 (856a3dac), php-sdk v1.1.0 (5d28e2d), macOS arm64 |

---

Each item gives the command, what it printed, and what would have helped.

### 1. `dagger module init <sdk> --name X` does not make the module main, and does not say so

`dagger module init php --name gotenberg-bundle -y` creates `.dagger/modules/gotenberg-bundle/`. Because `--name` is given, the module is not selected as main, so `dagger call phpstan` fails and every call needs `dagger call gotenberg-bundle phpstan`. The output does not mention it.

Would help: naming a module should not decide whether it becomes main. At least, print "not selected as main".

### 2. Replacing the SDK module is a dead end

- `dagger module install dagger.io/sdk/php@main`, when an SDK module is already installed, refuses with `SDK "php" is already provided by module X` and suggests nothing.
- `dagger module uninstall X` then also deletes the `[sdks.php.scopes.*]` tables.
- `dagger sdk scope …` only edits an existing scope (`no SDK scope exists at path .`), so the scope has to be written back by hand.

Would help: the refusal points to `dagger module update X@<ref>`, which keeps the name and the scopes.

### 3. `dagger module version` fails for a module installed without a ref

It answers `has no explicit version request`. The lockfile knows which tag was resolved (v1.0.0 here).

Would help: print the resolved ref.

### 4. `dagger module update` prints its error before its intent

`dagger module update php-sdk@bump-sdk-helpers`, with a branch that does not exist in the repository, prints `repository does not contain ref` and then `Updating "php-sdk": main -> bump-sdk-helpers`. `dagger.toml` is rightly left unchanged, but the last line reads as if the update happened.

Would help: print the error last, or drop the intent line when the update fails.

### 5. Selecting and listing checks

- `dagger check php-sdk:stale` answers `no checks matched pattern`. What works is `--php-sdk --check stale` or the link `dag://?check=php-sdk/generate/stale`.
- `dagger check -l` prints only the end of a check's path in its CHECK column: `stale` for `php-sdk/generate/stale`, and `nested` for a check on a nested object whose link is `gotenberg-bundle/probe/nested`.
- `--check probe` and `--check 'probe/*'` select nothing, so a group of nested checks cannot be run by its prefix.

This area is being reworked: dagger/dagger#15125 (open) and dagger/dagger#15177 (open pull request). A comment there may be more useful than a new issue.

### 6. `dagger module recommend` prints nothing on a PHP project

On a repository with `composer.json`, `phpunit.xml` and `phpstan.dist.neon`, the command prints nothing at all: no recommendation and no "nothing found".

Would help: recommend `dagger.io/sdk/php` when a `composer.json` is present. Otherwise, say that nothing matched and point to `dagger module search`.

### 7. An unrelated error line under every failing PHP SDK check

Each failing check or generator of the PHP SDK module also shows this line in the trace:

```
JSONValue.asString: json: cannot unmarshal object into Go value of type string
```

It hides the real error for a newcomer.

### 8. `dagger init` trace

The trace says "downloading … 28 B" for a `dagger.toml` that is 0 bytes.
