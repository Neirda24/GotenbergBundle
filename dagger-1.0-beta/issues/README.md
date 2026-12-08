# Brouillons d'issues Dagger 1.0 beta

Brouillons écrits le 2026-11-23, sauf php-sdk-07 (2026-12-08). Aucun n'est publié chez Dagger.

Chaque fichier a deux parties : un tableau d'en-tête (dépôt cible, type, signalement existant, versions testées), puis le corps de l'issue en anglais, prêt à coller.

Versions testées : Dagger v1.0.0-beta.28 (856a3dac), php-sdk v1.1.0 (5d28e2d), dagger-for-github v8.4.1.

## À publier éventuellement

| Fichier | Dépôt | Type | Mon avis |
| --- | --- | --- | --- |
| [php-sdk-01](php-sdk-01-composer-lock-ignored.md) | dagger/php-sdk | Bug | À publier : touche toute lib PHP, erreur incompréhensible |
| [php-sdk-02](php-sdk-02-readme-check-return-type.md) | dagger/php-sdk | Doc | À publier : l'exemple du README ne marche pas |
| [php-sdk-03](php-sdk-03-template-prefer-stable.md) | dagger/php-sdk | Bug | À publier : casse la CI de tout module au fil du temps |
| [php-sdk-04](php-sdk-04-generate-does-not-recreate-sdk.md) | dagger/php-sdk | Bug | À publier : c'est ce qui oblige à commiter `sdk/` |
| [php-sdk-05](php-sdk-05-migration-default-path.md) | dagger/php-sdk | Doc | À publier, peut se fusionner avec dagger-01 |
| [php-sdk-06](php-sdk-06-stale-entrypoint-not-signalled.md) | dagger/php-sdk | Demande | Utile, moins urgent |
| [php-sdk-07](php-sdk-07-preview-published-libs.md) | dagger/php-sdk#53 ou Discord | Retour | Réponse au message Discord sur la preview (2026-12-08, beta.31) : testé en local, puis sur GitHub dans la PR 13 du fork |
| [dagger-01](dagger-01-workspace-migrate-php-layout.md) | dagger/dagger | Bug | À publier |
| [dagger-02](dagger-02-lock-prune.md) | dagger/dagger | Demande | Utile, moins urgent |
| [dagger-03](dagger-03-changeset-without-tty.md) | dagger/dagger | Bug | À publier : touche la CI et les scripts |
| [dagger-04](dagger-04-develop-removed-hint.md) | dagger/dagger | Demande | Petit, facile à corriger |
| [dagger-05](dagger-05-cli-papercuts.md) | dagger/dagger | Divers | À découper ou à poster en un seul retour |
| [dagger-06](dagger-06-docs-php-and-action-version.md) | dagger/dagger | Doc | À publier |
| [dagger-for-github-01](dagger-for-github-01-second-use-fails.md) | dagger/dagger-for-github | Bug | À publier : vu sur GitHub, reproduction simple |
| [dagger-for-github-02](dagger-for-github-02-check-input-ignored.md) | dagger/dagger-for-github | Bug ou doc | À tester avant : lu dans le code, pas exécuté |

## Sans brouillon : déjà signalé, ou voulu

| Constat | Statut en amont | Ce qu'il reste à faire |
| --- | --- | --- |
| Warning `failed to open git repository err="branch config: invalid merge"` à chaque commande | Déjà signalé : [dagger/dagger#12953](https://github.com/dagger/dagger/issues/12953) (fermé sans correctif), [dagger/dagger#14352](https://github.com/dagger/dagger/issues/14352) (ouvert), [go-git#530](https://github.com/go-git/go-git/issues/530) (ouvert) | Cause chez nous : la branche locale `dagger-1.0`, créée par `gh pr checkout`, a `merge = refs/pull/283/head`. Supprimer cette branche, ou corriger sa config, fait disparaître le warning. |
| `dagger generate -y` sort en code 0 quand le module ne se charge pas | Voulu : [dagger/dagger#13575](https://github.com/dagger/dagger/pull/13575). L'option `--require-load` le fait échouer | Rien. Le vrai problème est dans php-sdk-04. |
| La génération rajoute `!/sdk/` dans le `.gitignore` du module quand une autre règle les suit | Documenté dans le README de php-sdk (section Git) | Rien : mettre `!/composer.lock` avant ces lignes. |
| Sélection et nommage des checks imbriqués | En cours de refonte : [dagger/dagger#15125](https://github.com/dagger/dagger/issues/15125), [dagger/dagger#15177](https://github.com/dagger/dagger/pull/15177) | Un commentaire là-bas plutôt qu'une issue (voir dagger-05, point 5). |
| Plus de cache distant pour les runners éphémères | Répondu : [dagger/dagger#13405](https://github.com/dagger/dagger/issues/13405) (abandon voulu, remplaçant annoncé), [dagger/dagger#15158](https://github.com/dagger/dagger/issues/15158) (ouvert) | Suivre #15158. La question d'une offre open source n'est posée nulle part. |

## Avant de publier

- Le dépôt dagger/php-sdk n'a encore aucune issue : vérifier qu'il les accepte, sinon passer par dagger/dagger.
- Relancer chaque reproduction sur la beta du jour : la branche `main` de dagger/dagger avait 321 commits d'avance sur beta.28 le 2026-11-23.
- Les liens vers les runs GitHub du fork expirent au bout de 90 jours.
