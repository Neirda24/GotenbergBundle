# Dagger 1.0 beta: test feedback and CI recommendations

Write-up of the test of Dagger 1.0 beta on this bundle's CI, from 2026-11-23 to 2026-12-08. The pull requests of [the stack](https://github.com/Neirda24/GotenbergBundle/stack/8) apply it, this folder explains it.

| File | Language | What it holds |
| --- | --- | --- |
| [feedback.md](feedback.md) | English | Feedback for the Dagger team: what still blocks or misleads a PHP user, what works well, and what was fixed since the first round |
| [recommandations.md](recommandations.md) | French | Recommendations for this bundle's CI on Dagger 1.0, and what each pull request of the stack measured on GitHub |
| [issues/](issues/README.md) | English drafts, French index | One draft per finding, ready to open as an issue, and the list of what was dropped. None is published |

Everything was checked again on 2026-12-08, on Dagger v1.0.0-beta.31, the latest beta, and on dagger/dagger `main` at 2511e7ae, with php-sdk v1.4.1. `feedback.md` and the drafts keep only what still reproduces there. `recommandations.md` keeps the dates and numbers of the day each part was written, and has a section on what that check changed.
