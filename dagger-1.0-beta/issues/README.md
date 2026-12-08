# Brouillons d'issues Dagger 1.0 beta

Brouillons écrits le 2026-11-23, sauf php-sdk-07 et dagger-07 (2026-12-08), et tous revérifiés le 2026-12-08. Aucun n'est publié chez Dagger.

Chaque fichier a deux parties : un tableau d'en-tête (dépôt cible, type, signalement existant, versions testées), puis le corps de l'issue en anglais, prêt à coller.

Versions revérifiées le 2026-12-08 : Dagger v1.0.0-beta.31 (04ffbcb4), la dernière beta, et la branche `main` de dagger/dagger (2511e7ae, 982 commits après beta.31, qui s'annonce v1.0.0-beta.32) ; php-sdk v1.4.1 (785f05f) ; dagger-for-github v8.4.1. Premier passage le 2026-11-23 sur beta.28 et php-sdk v1.1.0.

## À publier, du plus utile au moins utile

Tout ce qui suit se reproduit encore sur la dernière beta, et sur `main` quand `main` peut le lancer.

| Fichier | Dépôt | Type | Mon avis |
| --- | --- | --- | --- |
| [php-sdk-01](php-sdk-01-composer-lock-ignored.md) | dagger/php-sdk | Bug | À publier en premier : touche toute lib PHP dès le premier `dagger check`, avec une erreur qui ne nomme pas la cause |
| [dagger-01](dagger-01-workspace-migrate-php-layout.md) | dagger/dagger | Bug | À publier : la migration documentée s'arrête à sa deuxième commande pour un module PHP 0.x. Plus grave qu'au premier passage, où elle ne bloquait qu'après un passage sur `main` |
| [php-sdk-05](php-sdk-05-migration-default-path.md) | dagger/php-sdk | Doc et garde-fou | À publier avec dagger-01 : le README ne décrit pas la route qui marche, et une clé oubliée fait réécrire le `composer.json` du projet |
| [php-sdk-03](php-sdk-03-template-prefer-stable.md) | dagger/php-sdk | Bug | À publier : casse la CI de tout module au fil du temps. Le correctif est précisé (il faut aussi supprimer le lock) |
| [dagger-07](dagger-07-host-file-same-size-mtime.md) | dagger/dagger | Bug | Nouveau, à publier : faux échec d'un check `stale`, reproduit sans PHP en trois commandes |
| [php-sdk-04](php-sdk-04-generate-does-not-recreate-sdk.md) | dagger/php-sdk | Bug | À publier : c'est ce qui oblige à commiter `sdk/`, preview comprise |
| [dagger-03](dagger-03-changeset-without-tty.md) | dagger/dagger | Bug | À publier : touche tout script qui passe `--progress plain`, alors que le mode par défaut répond déjà bien |
| [dagger-for-github-01](dagger-for-github-01-second-use-fails.md) | dagger/dagger-for-github | Bug | À publier : vu sur GitHub, la sonde échoue encore. Le dépôt est peu actif |
| [php-sdk-02](php-sdk-02-readme-check-return-type.md) | dagger/php-sdk | Doc | À publier : petit et certain, l'exemple du README ne charge pas |
| [dagger-06](dagger-06-docs-php-and-action-version.md) | dagger/dagger | Doc | À publier : réécrit, la page PHP a été refaite entre-temps |
| [php-sdk-07](php-sdk-07-preview-published-libs.md) | dagger/php-sdk#53 ou Discord | Retour | Réponse au message Discord sur la preview : chiffres recomptés, marche aussi sur `main` |
| [php-sdk-06](php-sdk-06-stale-entrypoint-not-signalled.md) | dagger/php-sdk | Doc | Réduit à une phrase à ajouter au README : la doc Dagger l'a déjà |
| [dagger-05](dagger-05-cli-papercuts.md) | dagger/dagger | Divers | Réduit à 3 points sur 8, à poster en un seul retour |
| [dagger-02](dagger-02-lock-prune.md) | dagger/dagger | Demande | Utile, moins urgent |
| [dagger-04](dagger-04-develop-removed-hint.md) | dagger/dagger | Demande | Petit : à joindre à un autre retour plutôt qu'à ouvrir seul |
| [dagger-for-github-02](dagger-for-github-02-check-input-ignored.md) | dagger/dagger-for-github | Bug ou doc | À tester avant : lu dans le code, toujours pas exécuté |

## Retiré après la revérification du 2026-12-08

| Constat du premier passage | Pourquoi il sort |
| --- | --- |
| Aucun module PHP ne pouvait être créé ni généré (sdk-helpers) | Corrigé dans php-sdk v1.1.0, et toujours bon en v1.4.1 |
| `dagger install dagger.io/sdk/php` installait la v1.0.0 | Corrigé : il installe la v1.4.1 |
| `dagger check -l` n'affichait que la fin du nom d'un check | Corrigé dans beta.31 : colonnes MODULE, NAME, DESCRIPTION et LINK, avec le nom complet |
| Impossible de lancer un groupe de checks par son préfixe | Voulu et documenté (`dagger help links`) : `--check` compare la fin du chemin, et `dagger check <préfixe>` sélectionne le groupe |
| `dagger module recommend` muet sur un projet PHP | Il affiche « No recommendations. », et le catalogue n'a aucun module PHP à recommander |
| Ligne `JSONValue.asString` sous chaque check du SDK en échec | Disparue avec php-sdk v1.4.1 |
| `dagger workspace migrate --no-apply` ne montre que des compteurs | Documenté tel quel dans la page Migrate |
| Module SDK nommé `dagger-php-sdk` par la migration et `php-sdk` par `install` | Voulu : la migration garde le nom historique |
| « La génération rajoute `!/sdk/` quand `sdk/` est ignoré » | Faux : elle échoue et ne touche pas au `.gitignore` |
| « `dagger generate --php-sdk -y` sort en code 1 » | Faux : il sort en code 0, et le flag porte le nom du module SDK |
| « La doc PHP de Dagger décrit encore le runtime intégré » | Périmé : la page a été refaite le 2026-11-24 |
| `dagger module update` affiche son erreur avant son intention ; « 28 B » dans la trace de `dagger init` | Toujours vrais, trop petits pour une issue |
| Un `Directory` en argument résout son image avant tout `sync()` | Comportement normal d'un argument : une astuce, pas un retour |

## Sans brouillon : déjà signalé, ou voulu

| Constat | Statut en amont | Ce qu'il reste à faire |
| --- | --- | --- |
| Warning `failed to open git repository err="branch config: invalid merge"` à chaque commande | Déjà signalé : [dagger/dagger#12953](https://github.com/dagger/dagger/issues/12953) (fermé sans correctif), [go-git#530](https://github.com/go-git/go-git/issues/530) (ouvert depuis 2022) | Cause chez nous : la branche locale `dagger-1.0`, créée par `gh pr checkout`, a `merge = refs/pull/283/head`. Supprimer cette branche, ou corriger sa config, fait disparaître le warning. |
| `dagger generate -y` sort en code 0 quand le module ne se charge pas | Voulu : [dagger/dagger#13575](https://github.com/dagger/dagger/pull/13575). L'option `--require-load` le fait échouer | Rien. Le vrai problème est dans php-sdk-04. |
| La génération rajoute `!/sdk/` dans le `.gitignore` du module quand une autre règle les suit | Documenté dans le README de php-sdk (section Git) | Rien : mettre `!/composer.lock` avant ces lignes. |
| Plus de cache distant pour les runners éphémères | [dagger/dagger#13405](https://github.com/dagger/dagger/issues/13405) fermé (abandon voulu, remplaçant annoncé) ; [dagger/dagger#15158](https://github.com/dagger/dagger/issues/15158) fermé le 2026-11-29 sans suite ; [dagger/dagger#15273](https://github.com/dagger/dagger/pull/15273), fusionné le 2026-12-07, ajoute sur `main` un client de cache distant qui demande une URL et un jeton d'engine, sans doc publique | La question d'une offre open source n'est posée nulle part : à poser avec le retour de test. |

## Avant de publier

- dagger/php-sdk accepte les issues : elles sont activées, avec les formulaires de l'organisation, et le dépôt n'en a encore reçu aucune.
- dagger/dagger-for-github les accepte aussi, mais son dernier push date du 2026-10-31 et son README le présente comme une passerelle de migration.
- Exécuter dagger-for-github-02 dans un workflow avant de l'envoyer.
- Relancer les reproductions une fois la beta.32 étiquetée : `main` n'est pas une version publiée, et elle ne charge pas encore un module PHP 0.x (le runtime intégré se résout par une étiquette qui n'existe pas).
- Les liens vers les runs GitHub du fork expirent au bout de 90 jours.
