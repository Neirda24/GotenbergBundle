# Docs: the "Migrate to v1" page does not cover a PHP module, and the SDK pages show an old `dagger-for-github`

| | |
| --- | --- |
| Repository | dagger/dagger (docs) |
| Kind | Documentation |
| Existing report | None found on 2026-12-08 |
| Checked against | docs.dagger.io on 2026-12-08 |

---

### Migrate to v1

The page gives the sequence `dagger workspace migrate`, `dagger generate -y`, commit. For a PHP module created by 0.x, the second command is refused (reported separately). What the page leaves a PHP user to find alone:

- It never mentions PHP. Its only SDK example is Go.
- Its example keeps a module with `source = ".dagger"`. It does not say that an SDK module may refuse that layout, which the PHP SDK does.
- It does not mention the generated entrypoint. Its list of files to commit names Go files, not the generated `sdk/` directory or `composer.lock`.
- It covers `defaultPath` only for toolchains (`legacy-default-path`). When the manifest moves next to the sources, a relative `#[DefaultPath('.')]` changes meaning without any error.

A short "PHP" section, or a link to the PHP reference page's "Migrate from the built-in PHP runtime" section, would close the gap.

### SDK reference pages

The CI example of the PHP reference page uses `actions/checkout@v4` and `dagger/dagger-for-github@v6`. The current majors are v7 and v8. The same `@v6` is in the pages of the other SDKs.

### Module catalog

In `https://dagger.io/modules.json`, the `docsUrl` of every SDK entry answers 404: `https://docs.dagger.io/reference/modules/sdk/php`, and the same for go, python, typescript, dang and java. The pages live under `/reference/sdks/<name>`.

### No page for CI on GitHub-hosted runners

The 1.0 docs have no page for GitHub Actions. The self-hosting page says not to run engines on ephemeral machines, and the remote cache settings of 0.x are gone, so a project on GitHub-hosted runners does not know what to expect. One paragraph would help: every job starts a cold engine, and what the supported options are.
