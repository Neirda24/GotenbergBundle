# CI GotenbergBundle sur Dagger 1.0 — recommandations

Nov 23, 2026 · Adrien Roches

## En bref

La CI tourne sur Dagger v1.0.0-beta.28 : toutes ses commandes passent en local, sur un engine neuf comme sur un engine chaud, les 17 lignes de la matrice comprises. Sur GitHub, la PR de test passe aussi, et une stack de 6 PR applique les recommandations. Le cache GitHub Actions n'a jamais rien fait, et la 1.0 n'a plus de cache distant documenté : le gain vient de moins de démarrages d'engine : 23 par push avant le port, 3 au bout de la stack.

Les trois priorités :

1. Supprimer les étapes `actions/cache` et regrouper les vérifications dans un seul job, donc un seul engine.
2. Passer les vérifications en `#[Check]`, la doc et le style en `#[Generate]` : `dagger check` devient la CI entière, en local comme sur GitHub.
3. Épingler ce qui bouge seul (actions-up, php-cs-fixer, images `:latest`, ref du SDK) et committer un `dagger.lock` propre.

## Revérifié le 8 décembre 2026

Tout ce document a été recontrôlé le 8 décembre 2026 sur Dagger v1.0.0-beta.31, la dernière beta, et sur la branche `main` de dagger/dagger, qui s'annonce beta.32, avec php-sdk v1.4.1. Les recommandations tiennent. Ce qui change :

- **`dagger check -l` affiche le nom complet des checks** depuis beta.31 (`codingStyle.stale`, `generate.stale`), avec leur module. Des noms uniques ne sont plus nécessaires.
- **Un groupe de checks se lance par le début de son lien** : `dagger check coding-style`, sans `--check`. L'option `--check` compare la fin du chemin, et c'est voulu.
- **`prefer-stable` ne suffit pas sur un lock existant.** Il faut aussi supprimer `.dagger/composer.lock` avant de régénérer, sinon 17 paquets restent sur leur branche de dev. Le module du bundle n'en a plus qu'un, `dagger/dagger`.
- **Un check `stale` peut échouer à tort en local.** `dagger generate -y` date certains fichiers du 2 janvier 1980, et l'engine ne voit pas un fichier modifié dont la taille et la date n'ont pas changé. Après deux générations de suite, le check compare alors l'ancien contenu : `touch` sur le fichier le règle. La CI n'est pas touchée, car un checkout redate tous les fichiers.
- **Le SDK PHP est en v1.4.1.** La recommandation 5 cite `dagger.io/sdk/php@v1.1.0` : prendre la dernière version étiquetée.
- **La migration par défaut d'un module 0.x est refusée** dès le premier `dagger generate -y`, puisque le SDK installé sans ref est maintenant la v1.4.1. Sans effet sur le bundle, déjà migré.
- **Cache distant.** Un client de cache distant est arrivé sur `main` le 7 décembre ([dagger/dagger#15273](https://github.com/dagger/dagger/pull/15273)), sans documentation : il demande une URL de cache et un jeton d'engine. Rien d'utilisable pour l'instant.

Le détail est dans le [retour de test](feedback.md).

## Appliqué dans la stack

Les recommandations sont appliquées dans 6 PR draft empilées sur la PR de test, sur le fork : [stack #8](https://github.com/Neirda24/GotenbergBundle/stack/8). Les 7 PR passent sur GitHub, y compris après le rebase du 8 décembre 2026 sur `1.x`.

Les quatre premières couches retirent 3 jobs et environ 3 min 30 de runner sur 20 par push, pour la même attente. La cinquième fait tourner la matrice dans un seul engine : 3 jobs au lieu de 20 et environ 4 min 30 de runner au lieu de 16 min 24, pour 15 à 35 s d'attente en plus.

| PR | Contenu | Jobs | Temps de runner | Attente | Job Checks |
| --- | --- | --- | --- | --- | --- |
| [#6](https://github.com/Neirda24/GotenbergBundle/pull/6) | Port sur Dagger 1.0 beta.28 | 23 | 20 min 00 | 1 min 45 | 4 jobs, 219 s au total |
| [#7](https://github.com/Neirda24/GotenbergBundle/pull/7) | Un seul workflow, sans les étapes de cache | 20 | 17 min 13 | 1 min 39 | 67 s |
| [#9](https://github.com/Neirda24/GotenbergBundle/pull/9) | Rôles `#[Check]`, `#[Generate]`, `#[Up]` et sources lues par `Workspace` | 20 | 16 min 56 | 1 min 38 | 63 s |
| [#10](https://github.com/Neirda24/GotenbergBundle/pull/10) | actions-up et php-cs-fixer épinglés, Dependabot pour les actions | 20 | 16 min 54 | 1 min 57 | 55 s |
| [#11](https://github.com/Neirda24/GotenbergBundle/pull/11) | Conteneur PHP construit sans être exécuté | 20 | 16 min 24 | 1 min 40 | 51 s |
| [#12](https://github.com/Neirda24/GotenbergBundle/pull/12) | Matrice PHPUnit dans un seul engine | 3 | 4 min 27, puis 4 min 33 | 2 min 13, puis 1 min 57 | 84 s, puis 69 s |

Une mesure par PR, deux pour #12, sur les runners du fork : les écarts de quelques secondes entre #9, #10 et #11 sont du bruit. Le code du job Checks ne change pas entre #11 et #12 : ses 84 puis 69 s, contre 51 s, donnent une idée de l'écart d'un runner à l'autre.

**Après le rebase du 8 décembre 2026.** Le tableau ci-dessus date d'avant. Depuis, `1.x` lance PHPStan une fois par version de Symfony (4 lignes) et la matrice de tests a 14 lignes au lieu de 17. Les couches #7 à #11 gardent ces 4 jobs PHPStan, #12 les fait tourner dans le même engine que PHPUnit, et [#13](https://github.com/Neirda24/GotenbergBundle/pull/13) ajoute le SDK PHP en preview. Une mesure par PR :

| PR | Jobs | Temps de runner | Attente |
| --- | --- | --- | --- |
| #6 | 24 | 20 min 16 | 3 min 49 |
| #7 | 21 | 18 min 52 | 3 min 44 |
| #9 | 21 | 17 min 47 | 3 min 41 |
| #10 | 21 | 18 min 44 | 4 min 05 |
| #11 | 21 | 18 min 28 | 1 min 55 |
| #12 | 3 | 4 min 56 | 3 min 07 |
| #13 | 3 | 4 min 08 | 2 min 22 |

Les 7 runs sont partis en même temps : de #6 à #10, les jobs ont attendu un runner une à deux minutes, et cette file est comptée dans l'attente. #11, #12 et #13 ont démarré tout de suite.

Ce qui diffère du plan de ce doc :

- **Ordre.** Le workflow unique passe avant les rôles. Il lance la CI sur toute PR, quelle que soit sa base : sans lui, les couches hautes d'une stack n'ont aucune CI.
- **Setup matrix reste un job jusqu'à #11.** Le fusionner dans Checks doublerait le temps d'attente, et un échec de style masquerait les résultats des tests. #12 le supprime : la fonction lit la matrice elle-même.
- **dagger-for-github une seule fois par job.** La v8.4.1 échoue à son deuxième appel avec Dagger 1.0 : sa sonde `dagger --silent version` est refusée. Vu sur GitHub, corrigé dans #7.
- **La validation des URLs n'est pas un check.** Elle dépend de sites externes : elle a échoué une fois sur GitHub et une fois en local, sur un timeout d'exiftool.org.
- **Non fait.** La ref du SDK reste `@main`, voulue pendant la beta. `tests-matrix all` manque toujours de mémoire. Le rafraîchissement planifié de `dagger.lock` demande un workflow qui ouvre une PR.

Après #11, il reste environ 14 minutes de runner sur 16 dans les 17 jobs de la matrice, à 50 s chacun, dont l'essentiel sert à démarrer l'engine.

### La matrice dans un seul engine (#12)

Un job Tests remplace Setup matrix et les 17 jobs de test : la CI passe de 16 min 24 à environ 4 min 30 de runner par push, et attend 15 à 35 s de plus. La fonction `phpunit-matrix`, écrite avec le SDK PHP, construit les 17 conteneurs sans les exécuter, puis demande tous les résultats en un appel : l'engine les lance en parallèle. Les 17 PHPUnit prennent 119 puis 109 s sur un runner GitHub, contre 47 s en local sur un engine vide.

Depuis le rebase, #12 fait aussi tourner la matrice PHPStan dans le même job, avec une fonction `phpstan-matrix` : 3 jobs au lieu de 21, 4 min 56 de runner au lieu de 18 min 28, et 3 min 07 d'attente au lieu de 1 min 55. Les 14 PHPUnit prennent 144 s, puis les 4 PHPStan 30 s : les deux matrices tournent l'une après l'autre, d'où la minute d'attente en plus.

Ce que ce choix change :

- **Un check au lieu de 17.** GitHub n'affiche plus une ligne par version de PHP et de Symfony. Le détail est dans le résumé du job : un tableau d'une ligne par combinaison, puis la sortie de PHPUnit pour celles qui échouent.
- **Pas de relance d'une seule ligne.** Relancer le job relance les 17.
- **Les échecs restent isolés.** Une ligne qui échoue, ou qui ne démarre pas (image introuvable, installation en échec), a sa ligne dans le rapport et ne masque pas les autres. Testé en local sur ces trois cas, pas sur GitHub, où les 17 lignes passent.
- **Les lignes tolérées le restent.** Un échec sur Symfony 8.2 est signalé sans faire échouer le job.
- **Moins de runners occupés.** 3 jobs simultanés par push au lieu de 20.

La décision à prendre : garder #12 si les minutes de runner et les jobs simultanés comptent plus que la lecture directe des 17 lignes dans la liste des checks.

## Pourquoi `.dagger/sdk` est commité

Avec php-sdk v1.1.0 comme avec la v1.4.1, il n'y a pas d'autre montage qui marche : sans ce dossier le module ne se charge pas, et rien ne sait le recréer. Testé sur un clone de la branche :

| Cas | Résultat |
| --- | --- |
| `sdk/` présent mais ignoré par `.dagger/.gitignore` | Le module ne se charge plus : l'engine applique les `.gitignore` et ne voit pas l'entrypoint. |
| `sdk/` absent, comme dans un checkout de CI | `dagger call` échoue. `dagger generate` ne recrée rien : le module est ignoré faute de se charger, et la commande sort quand même en code 0. |
| `sdk/` présent, non suivi, exclu par `.git/info/exclude` | Fonctionne : l'engine ne lit pas ce fichier. Utile en local seulement, la CI n'aurait pas le dossier. |

Le dossier contient l'entrypoint Dang (4 fichiers), le client PHP généré et le runtime du SDK, que Composer installe comme dépôt local. C'est la convention de Go (code généré commité, avec un check de fraîcheur), pas celle de PHP, où `vendor/` reste hors du dépôt.

Ce qui en limite le coût : `.dagger/.gitattributes` marque déjà `sdk/**` comme généré, donc GitHub replie ces fichiers dans les diffs ; `/.dagger` est en export-ignore, donc hors des archives Composer ; le check `stale` garantit que le dossier correspond aux sources. La demande à faire à Dagger est dans le retour de test : pouvoir régénérer le SDK depuis un checkout qui ne l'a pas.

### Preview : la bibliothèque installée depuis Packagist

La branche preview du SDK PHP ([dagger/php-sdk#53](https://github.com/dagger/php-sdk/pull/53)) réduit `.dagger/sdk` de 215 fichiers à 8, mais ces 8 fichiers restent à commiter. Elle installe `dagger/dagger` et `dagger/clients-core` depuis Packagist, en `dev-main` jusqu'à la beta.32. Testée le 8 décembre 2026 sur Dagger beta.31, en local puis sur GitHub.

|  | SDK v1.1.0 (la stack) | Preview |
| --- | --- | --- |
| Fichiers dans `.dagger/sdk` | 215 | 8 |
| Lignes dans `.dagger/sdk` | 18 876 | 591 |
| Fichiers suivis dans `.dagger` | 227 | 20 |

- **Ce qui marche.** La bascule se fait sans retouche à la main. Les 7 checks passent, comme les matrices PHPUnit (14 lignes) et PHPStan (4 lignes), en local et sur GitHub.
- **Ce qui ne change pas.** Un checkout sans `sdk/` ne charge pas le module, et rien ne le recrée.
- **Le risque en CI.** Le check `stale` du SDK devrait échouer dès que `dev-main` avance : sur un runner l'engine est neuf à chaque job, et Composer reprend la dernière version. Simulé en local seulement : la branche n'a pas bougé depuis le 3 décembre. Sur GitHub le check est passé au premier run, le jour de la génération.
- **Sur GitHub.** #13 passe : 3 jobs, 4 min 08 de runner et 2 min 22 d'attente, contre 4 min 56 et 3 min 07 pour #12. Un seul run de chaque : l'écart peut venir du runner autant que du SDK ou du passage de beta.28 à beta.31.

La couche est la PR [#13](https://github.com/Neirda24/GotenbergBundle/pull/13), au sommet de la stack. Elle passe aussi la CI et les docs de beta.28 à beta.31, que la preview cible. L'échec de PHPStan vu avant le rebase venait de Symfony 8.2.0, pas de la preview : `1.x` le corrige.

## Le port et sa vérification

Sur le module déjà migré, le port de la CI se résume à un changement de version dans les workflows. Tout ce que la CI lance passe sur Dagger v1.0.0-beta.28, y compris sur un engine neuf au cache vide. Le worktree `dagger-1.0-upgrade` porte le tout ; rien n'est commité.

Ce qui change :

- **Manifestes.** `dagger.json` devient `dagger.toml` et `dagger.lock` à la racine, plus `.dagger/dagger-module.toml`. L'entrypoint généré `.dagger/sdk/` et `.dagger/composer.lock` sont à committer, comme le demande le README du SDK PHP.
- **`.dagger/.gitignore`.** Il gagne `!/sdk/`, `!/sdk/**` et `!/composer.lock`, sinon la règle `composer.lock` de la racine cache le lock du module et `dagger generate` échoue.
- **Sources du module.** `#[DefaultPath('/')]` remplace `'.'`, qui désigne désormais `.dagger/` puisque le manifeste y a bougé. `dag()` devient `core()`.
- **Workflows.** Les 7 appels à dagger-for-github passent de `version: 'latest'` à `version: '1.0.0-beta.28'`. `latest` installe la 0.21.x, qui ne lit pas `dagger.toml`.
- **`.gitattributes`.** `dagger.toml` et `dagger.lock` remplacent `dagger.json` en export-ignore.
- **CONTRIBUTING.md et AGENTS.md.** Ils passent à la version 1.0 beta. `dagger develop` n'existe plus : il faut lancer `dagger generate` après une modification de `.dagger/src`. `generate-docs export --path` devient `--auto-apply`.
- **Dépendances du module.** `.dagger/composer.json` gagne `"prefer-stable": true`. Sans lui, `minimum-stability: dev` (mis aussi par `dagger module init php`) tirait une trentaine de paquets sur leurs branches de dev, et le check `php-sdk/stale` aurait échoué à chaque commit de `symfony/console`. Dans `.dagger/.gitignore`, `!/composer.lock` passe avant les deux lignes générées, sinon la génération les rajoute à chaque passage.

Côté upstream, 1.x n'a pas bougé depuis b8aaefb (fetch du 23/11) : il n'y a rien à rebaser.

| Commande | Workflow | Résultat sur engine neuf |
| --- | --- | --- |
| `dagger call matrix` | unit-tests, Setup matrix | Les mêmes 17 combinaisons que la CI actuelle |
| `dagger call test --symfony-version … --php-version … --minimum-stability … phpunit` | unit-tests, une fois par ligne | 17 sur 17 OK, 1638 tests chacune, les 3 lignes Symfony 8.2 dev comprises |
| `dagger call php-cs-fixer check` | static | OK |
| `dagger call test phpstan` | static | No errors |
| `dagger call test validate-dependencies` | unit-tests, composer | No composer issues found |
| `dagger --auto-apply call generate-docs`, puis `git status docs` | doc | No changes to apply, aucun diff |
| `dagger call test validate-url-doc` | url-test | All external links are valid |
| `dagger call ci zizmor check stdout` | aucun (local) | No findings, workflows modifiés compris |
| `dagger call ci check` | aucun (local) | Échoue sur actions-up : actions/checkout v7.0.1 est sorti (7 occurrences). Sans lien avec le port. |
| `dagger call php-cs-fixer diff`, `dagger call test versions` | aucun (local) | OK |
| `dagger check` | aucun (local) | Le seul check déclaré, php-sdk/generate/stale, passe deux fois de suite après le correctif prefer-stable. |
| `dagger call tests-matrix all` | aucun (CONTRIBUTING.md) | Échoue par manque de mémoire sur une VM Docker de 16 Go : 17 PHPStan sans limite mémoire en parallèle. Même échec en 0.21.12, où c'est l'engine entier qui est tué. Pas une régression. |

Les commandes ont tourné en local (Mac, Docker) contre un engine lancé à part, avec un volume vide, puis contre l'engine habituel. Sur les runners GitHub, la PR de test (Neirda24/GotenbergBundle#6) passe aussi : 23 jobs sur 23.

## GitHub Actions : le cache

Le cache actuel ne sert à rien : aucun job n'a jamais rien restauré ni sauvé. De plus, Dagger 1.0 n'a plus de cache distant documenté pour des runners éphémères. Le vrai levier est de démarrer moins d'engines à froid, pas de mettre le cache de l'engine en cache.

Le diagnostic :

- **Mauvais chemins.** Les 5 étapes `actions/cache` visent `~/.config/dagger` (identifiants et config du CLI) et `~/.cache/dagger` (binaires du CLI téléchargés par les SDK clients). Le cache de l'engine vit dans le volume `/var/lib/dagger` du conteneur `dagger-engine-*`, qui meurt avec la VM.
- **Jamais rien sauvé.** Dans le run unit-tests du 23/11 sur b8aaefb, chaque job affiche « Cache not found for input keys », puis en fin de job « Path(s) specified in the action for caching do(es) not exist, hence no cache is being saved ». Le dépôt a 0 cache GitHub.
- **Clé cassée.** Elle hashe `dagger.json`, qui disparaît avec la 1.0.
- **Le vrai coût est fixe.** Un push déclenche 23 jobs, soit environ 27 minutes de runner pour un peu moins de 3 minutes d'attente. Chacun installe le CLI, tire l'image de l'engine, charge le module PHP, refait `apt` et `composer update`. Un job de matrice passe 66 à 85 s dans l'étape Dagger, et Setup matrix 36 s rien que pour calculer la matrice. Ces 23 jobs occupent aussi 23 des jobs simultanés que l'org sensiolabs partage entre tous ses dépôts.
- **Mesure locale.** Sur un engine neuf, charger le module prend 7 s et le premier job PHP 21 s, apt et composer compris. Toute la CI (6 jobs + 17 lignes de matrice) tient en à peu près 2 minutes dans un seul engine. C'est sur un Mac plus rapide qu'un runner à 4 vCPU, donc à lire comme un ordre de grandeur.

| Option | Ce que ça donne | Coût | Avis |
| --- | --- | --- | --- |
| A. Supprimer les 5 étapes `actions/cache` | Rien de perdu, un avertissement de moins dans 21 jobs sur 23 | Aucun | Oui, dans la PR du port |
| B. Regrouper les jobs : un job qui enchaîne les vérifications dans le même engine (`dagger check` une fois les rôles en place, sinon plusieurs `dagger call` dans un seul job), plus la matrice | 6 démarrages à froid deviennent 1 ; le conteneur PHP et Symfony se construit une fois pour phpstan, php-cs-fixer, composer et la doc | Aucun. La matrice reste en 17 jobs pour le temps d'attente, ou passe dans le même engine avec `tests-matrix` si l'on préfère libérer des runners. | Oui |
| C. `actions/cache` sur un `/var/lib/dagger` monté depuis le runner | Rien de documenté côté Dagger. L'état de l'engine atteint 6,4 Go après une CI complète, pour une limite par défaut de 10 Go par dépôt. | Sauvegarder et restaurer plusieurs Go par job coûte plus que ce que ça économise | Non |
| D. Engine persistant auto-hébergé (hôte Docker avec volume, ou runners ARC), atteint par `DAGGER_ENGINE` | Cache chaud partout. C'est le modèle que la doc 1.0 recommande. | Une machine à maintenir, et des PR de forks qui exécutent du code sur cette machine | Seulement si SensioLabs a déjà cette infra |
| E. Engines Dagger Cloud : `DAGGER_ENGINE=cloud` et l'input `cloud-token` | Cache persistant géré par Dagger | À partir de 20 $/mois (Starter). Aucune offre gratuite ni open source trouvée. | À demander à Dagger dans le retour de test |
| F. Cloud Checks (`dagger cloud checks on`) | Plus de workflow : les checks tournent sur les engines Dagger et reviennent en statuts de commit | Un compte Team Dagger Cloud et l'app GitHub. Coût pour un dépôt public non documenté. Les PR de forks n'ont pas de secrets. | À évaluer une fois les `#[Check]` en place |

Ce qui n'existe plus :

- `_EXPERIMENTAL_DAGGER_CACHE_CONFIG` et ses backends `gha` et `s3` : le client lit encore la variable, mais l'engine l'ignore depuis la v0.21.0 ([dagger/dagger#13405](https://github.com/dagger/dagger/issues/13405)).
- Magicache : il n'est plus documenté, et son URL répond 404.
- L'input `engine-stop` de dagger-for-github, qui servait à vider ce cache : c'est un no-op depuis la v8.2.0.

Sources : [dagger-for-github action.yml v8.4.1](https://github.com/dagger/dagger-for-github/blob/v8.4.1/action.yml), [doc 1.0 self-hosting](https://docs.dagger.io/self-hosting), [tarifs Dagger Cloud](https://dagger.io/pricing), logs du run GitHub du 23/11.

## GitHub Actions : le reste

Une fois le cache retiré, le gain vient d'un workflow unique, d'une seule version de Dagger à maintenir et de runs annulés quand une PR reçoit un nouveau push.

1. **Un seul `ci.yml`.** Les 4 workflows ont les mêmes déclencheurs (push et PR sur main et 1.x). Il suffirait d'un job `checks` qui enchaîne les vérifications dans un même engine, et d'un job `tests` en matrice. Les deux crons (matrice chaque nuit, URLs le 1er du mois) restent, filtrés par `if:` sur `github.event.schedule`.
2. **Une seule version de Dagger.** `version: '1.0.0-beta.28'` est répété 7 fois et doit suivre le CLI des contributeurs. `dagger.toml` n'a pas de clé de version : `engineVersion`, dans `dagger-module.toml`, fixe le niveau d'API, pas le CLI installé. Il faudrait un `env: DAGGER_VERSION` en tête du workflow unique, cité aussi dans CONTRIBUTING.md.
3. **`concurrency` par branche.** Avec `cancel-in-progress` pour les PR, un nouveau push annule les 23 jobs du précédent au lieu de les laisser tourner.
4. **Setup matrix fusionné dans `checks`.** Il passe 36 s à produire un JSON. Fusionné, il lance la matrice après les vérifications, ce qui évite 17 jobs quand PHPStan échoue ; en contrepartie, le temps d'attente s'allonge de la durée de `checks`.
5. **Des logs utiles.** `--silent` partout masque la progression des commandes. Il ne sert qu'au job qui lit le JSON de la matrice ; ailleurs, `--progress=plain` (défaut de l'action) aide à déboguer. Avec un `cloud-token`, l'action ajoute le lien de trace au résumé du job (`enable-github-summary: true`), si un plan Dagger Cloud est retenu.
6. **L'input `check` de l'action ne filtre rien.** Il déclenche un `dagger check` sans argument et ignore sa valeur. Pour filtrer : `verb: check` avec `args: --check …`.
7. **Permissions de url-test.yml.** C'est le seul workflow sans bloc `permissions` ; son commentaire `zizmor: ignore[excessive-permissions]` est posé sur la ligne `DAGGER_NO_NAG`. Il faudrait `contents: read`, comme les trois autres.
8. **Mises à jour des actions par Dependabot.** `dagger call ci check` signale aujourd'hui actions/checkout v7.0.1 sur les 7 usages. Dependabot (`package-ecosystem: github-actions`) met à jour les actions épinglées par SHA en ouvrant une PR, sans faire échouer une vérification à chaque release. zizmor reste un check.

Forme cible, une fois les `#[Check]` en place :

```yaml
env:
  DAGGER_VERSION: '1.0.0-beta.28'
  DAGGER_NO_NAG: '1'

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

jobs:
  checks:
    runs-on: 'ubuntu-latest'
    outputs:
      matrix: ${{ steps.matrix.outputs.output }}
    steps:
      - uses: actions/checkout@… # v7.0.1
        with:
          persist-credentials: false
      - uses: dagger/dagger-for-github@… # v8.4.1
        with:
          version: ${{ env.DAGGER_VERSION }}
          verb: 'check'
      - id: 'matrix'
        uses: dagger/dagger-for-github@… # v8.4.1
        with:
          version: ${{ env.DAGGER_VERSION }}
          call: 'matrix'
          dagger-flags: '--silent'

  tests:
    needs: 'checks'
    strategy:
      matrix:
        include: ${{ fromJson(needs.checks.outputs.matrix) }}
    # checkout, puis `dagger call test … phpunit` comme aujourd'hui
```

Dans le même job, le second appel à l'action réutilise l'engine du premier, cache compris.

## DX et bonnes pratiques Dagger 1.0

Le module tourne en 1.0 mais s'écrit encore comme en 0.x : `dagger call` partout, aucun rôle. L'essentiel du gain vient des trois rôles de fonction, qui feraient de `dagger check` la CI complète en une commande, en local comme sur GitHub.

| # | Recommandation | Ce que ça apporte | Effort |
| --- | --- | --- | --- |
| 1 | `#[Check]` sur les vérifications existantes : `phpstan`, `phpunit`, `validate-dependencies`, `validate-url-doc` dans `TestsGotenbergBundle`, `check` de `PhpCsFixer`, zizmor et actions-up dans `CiGotenbergBundle`. Retour `void` avec `->sync()`. | `dagger check` lance tout en parallèle dans un seul engine ; `dagger check -l` liste ce qui existe ; chaque échec donne un lien `dag://` à relancer. | S |
| 2 | `#[Generate]` sur `generate-docs` et sur `PhpCsFixer::fix` | `dagger generate` met à jour docs, style et SDK. Chaque générateur a son check `…/stale` gratuit, qui remplace le `git status ./docs` du workflow doc. | S |
| 3 | `#[Up]` sur un service Gotenberg 8, à partir de `gotenbergService()`, privé et inutilisé aujourd'hui | `dagger up` donne Gotenberg sur localhost:3000 pour essayer le bundle dans une app. | XS |
| 4 | Lire les sources une fois, dans le constructeur : `Workspace $ws` puis `$ws->directory('/', exclude: [...], gitignore: true)`, comme le template 1.0 | Supprime les 5 copies du bloc `DefaultPath` + `Ignore`. Ce bloc exclut `./.coverage/`, alors que le dossier s'appelle `coverage/`. | M |
| 5 | Épingler ce qui bouge seul : `npx -y actions-up`, `composer global require friendsofphp/php-cs-fixer`, les images `:latest`, et le SDK sur `dagger.io/sdk/php@v1.1.0` plutôt que `@main` | La CI donne le même résultat d'un jour à l'autre sur le même commit. Le lock fige les images, pas les paquets npm ou Composer installés au vol. | XS |
| 6 | Committer un `dagger.lock` propre, puis le rafraîchir avec `dagger lock update` dans une PR planifiée | Le lock actuel garde des entrées mortes (php-sdk v1.0.0, sdk-helpers v1.0.8 et v1.0.9). Il fige les digests `php:8.x` : sans rafraîchissement, les correctifs PHP n'arrivent plus. | XS |
| 7 | `/.dagger/sdk/** linguist-generated=true` dans `.gitattributes` | Déjà en place, rien à faire : le fichier .dagger/.gitattributes du module marque sdk/\*\* comme généré. GitHub replie donc déjà ces fichiers dans les diffs. | XS |
| 8 | CONTRIBUTING.md et AGENTS.md centrés sur `dagger check`, `dagger generate` et `dagger up` | Trois commandes à retenir au lieu de huit lignes `dagger call`. « Always run `dagger call test all` » devient « `dagger check` ». | XS |
| 9 | Alléger `phpContainer` : deux `stdout()` pendant la construction (répertoires Composer globaux) et `apt` refait pour chaque version de PHP | Moins de travail à froid sur chaque runner. Les deux appels `stdout()` forcent une exécution avant même que la fonction rende son conteneur. | S |
| 10 | Borner le parallélisme de tests-matrix (par lots de 4, par exemple), ou en retirer PHPStan, que le job static couvre déjà | La commande documentée dans CONTRIBUTING.md échoue aujourd'hui par manque de mémoire, en 0.21 comme en 1.0. | S |

Points testés pour les recommandations 1 et 2 :

- Un `#[Check]` ou un `#[Generate]` posé sur un sous-objet atteint par une fonction sans argument obligatoire est bien trouvé. Il tourne sous le lien `gotenberg-bundle/<fonction>/<check>`. `dagger check -l` montre le nom complet depuis beta.31 ; sur beta.28, il n'en montrait que le dernier segment.
- Un check accepte des arguments optionnels et tourne avec leurs valeurs par défaut. `dagger check` ne couvre donc que la combinaison par défaut (dernière Symfony stable, sa PHP minimale). La matrice reste un `dagger call test --php-version … phpunit` par ligne.
- `--check test` ou `--check 'test/*'` ne sélectionnent rien, car cette option compare la fin du chemin. Un groupe se lance par le début de son lien, passé en argument simple.
- `ci autofix` ne doit pas devenir un `#[Generate]`. Son check `stale` échouerait dès qu'une action GitHub publie une version. Il reste un `dagger call --auto-apply ci autofix`.

## Ordre proposé

Trois PR empilées avec `gh stack` : d'abord le port sans changement de comportement, puis les rôles, puis le workflow qui s'appuie dessus.

1. **Port Dagger 1.0**, c'est-à-dire le worktree actuel : module migré, workflows épinglés et docs, plus l'option A (suppression des étapes de cache) et un `dagger.lock` reconstruit. Une décision est à prendre avant : sans `dagger.json`, un CLI 0.21 ne charge plus le module. Il faut donc soit imposer la beta à tous les contributeurs, soit garder la PR ouverte jusqu'à la 1.0 stable.
2. **Rôles et sources** : recommandations 1 à 5 et 9 de la section DX.
3. **Workflow unique** : `ci.yml` avec `dagger check`, la matrice, `concurrency`, une seule version de Dagger, et Dependabot pour les actions.
4. **Plus tard** : demander à Dagger, dans le [retour de test](feedback.md), s'il existe une offre open source pour les engines Cloud ou les Cloud Checks (options E et F).
