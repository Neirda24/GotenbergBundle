# Docs: the 1.0 pages do not cover a PHP module's migration, and show an old `dagger-for-github`

| | |
| --- | --- |
| Repository | dagger/dagger (docs) |
| Kind | Documentation |
| Existing report | None found on 2026-11-23 |
| Checked against | docs.dagger.io on 2026-11-23, Dagger v1.0.0-beta.28, php-sdk v1.1.0 |

---

### Migrate to v1

The page gives the right sequence: `dagger workspace migrate`, `dagger generate -y`, commit. A PHP user still has to find the following alone:

- The page never mentions PHP, nor which SDK ref to install.
- Its example keeps a module with `source = ".dagger"` and a built-in runtime. It does not say that the SDK module may later refuse that layout (the PHP SDK does, from v1.1.0).
- It does not mention the generated entrypoint, nor that the generated `sdk/` directory and `composer.lock` have to be committed.
- It covers `defaultPath` only for toolchains (`legacy-default-path = true`). When the manifest moves next to the sources, a relative `#[DefaultPath('.')]` changes meaning without any error.

A short "PHP" section, or a link to the PHP SDK's README section "Migrate from the built-in PHP runtime", would close the gap.

### SDK reference pages

The CI example of the PHP SDK reference uses `dagger/dagger-for-github@v6`. The current major is v8.

### No page for CI on GitHub-hosted runners

The 1.0 docs have no page for GitHub Actions. The self-hosting page says not to run engines on ephemeral machines, and the remote cache settings of 0.x are gone, so a project on GitHub-hosted runners does not know what to expect. One paragraph would help: every job starts a cold engine, and what the supported options are.
