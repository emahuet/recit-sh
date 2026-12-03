---
name: recit-sh
description: Gérer les user stories dans récit.sh via le serveur MCP recit-sh (projets, US, statuts, tags, commentaires). À utiliser dès que l'utilisateur demande de créer, rédiger, reformuler, prioriser ou lister des user stories, de prendre une US pour la développer ou de la relire, et dès qu'un événement du cycle de dev touche un projet suivi dans récit.sh : création de branche, ouverture ou merge de pull request, déploiement. Le statut de l'US doit suivre le code à chaque fois, sans attendre qu'on le demande.
---

# User stories (récit.sh)

Les US vivent dans **récit.sh** et se manipulent par le serveur MCP `recit-sh`.
Le MCP fournit les outils, ce skill fixe la méthode : le statut d'une US suit le code
(branche, pull request, merge, déploiement) sans que l'utilisateur ait à le demander.

## Retrouver le projet

Le **slug du projet n'est pas forcément le nom du dépôt**. En cas de doute, appeler
`listProjects`, faire la correspondance, puis s'y tenir pour le reste de la session.

**Projet introuvable : chercher dans les archives avant de créer quoi que ce soit.**
`listProjects` masque les projets archivés. Relancer avec `includeArchived: true`. Si le
projet est archivé, ne pas créer de doublon ni le désarchiver de soi-même : le signaler à
l'utilisateur, qui décide. Créer un projet seulement s'il n'existe ni actif ni archivé.

## Le cycle des statuts

| Statut | Signification | Ce qui le déclenche |
|---|---|---|
| `DRAFT` | Toute US naît ici | Création |
| `READY` | Rôle, besoin, bénéfice et critères d'acceptation clairs | Affinage du backlog |
| `TODO` | Retenue pour être faite | Planification |
| `IN_PROGRESS` | Le travail commence : la branche est créée | Création de la branche |
| `REVIEW` | La pull request est ouverte | Ouverture de la PR |
| `DONE` | La PR est mergée | Merge, **après la relecture de l'utilisateur** |
| `VALIDATION` | Déployée en préproduction, on vérifie | Déploiement en préproduction |
| `PROD` | Déployée en production | Déploiement en production |
| `CANCELLED` | Abandonnée, gardée pour l'historique | Décision de l'utilisateur |

### Règles

- **Souplesse** : une US peut être prise en `DRAFT`, `READY` ou `TODO`. Prise en `DRAFT`,
  compléter d'abord ses critères d'acceptation et les montrer à l'utilisateur avant de la
  passer en `IN_PROGRESS`.
- **`REVIEW` → `DONE` n'est jamais automatique.** La relecture de l'agent ne remplace pas
  celle de l'utilisateur. Une US passe en `DONE` une fois la PR mergée, et la PR ne se merge
  qu'avec son accord.
- **Le déploiement fait avancer le statut, à chaque fois.** Préproduction : les US embarquées
  passent en `VALIDATION`. Production : elles passent en `PROD`. Y penser à chaque
  déploiement, même quand la demande ne parle pas des US.
- **Projet sans préproduction** : on saute `VALIDATION`, `DONE` → `PROD`.
- Pour savoir quelles US un déploiement embarque : les numéros `US-xxx` des commits et des
  branches depuis le dernier déploiement, recoupés avec les US en `DONE` (ou en
  `VALIDATION` pour un passage en production).
- Annoncer chaque changement de statut en une ligne (« US-12 → REVIEW »), sans demander la
  permission pour les transitions ci-dessus : elles découlent de l'événement.

## Lire l'US avant de coder et avant de relire

L'US et ses commentaires sont la spécification. Les commentaires portent souvent des
précisions ajoutées après coup, absentes des critères.

- **En prenant l'US** : `getStory` et `listComments`, puis bâtir le plan à partir des critères
  d'acceptation et des commentaires, pas seulement du titre.
- **Avant d'ouvrir la PR** : relire l'US et ses commentaires, puis vérifier critère par
  critère :
  - le comportement est-il implémenté ?
  - un test le couvre-t-il ? Sinon, écrire le test manquant.
  - un commentaire demande-t-il quelque chose que le code ne fait pas ?
- Rendre le résultat en liste : couvert, couvert sans test, non couvert. Un oubli se signale
  à l'utilisateur, il ne se corrige pas en silence.
- Si un critère semble faux ou dépassé, proposer de mettre à jour l'US (`updateStory`) plutôt
  que de s'en écarter sans trace.

### Un relecteur séparé

Quand l'agent peut lancer des sous-agents, la vérification critère par critère revient à
**un sous-agent neuf**, qui relit le diff sans connaître le raisonnement de celui qui a codé.
Celui qui a écrit le code voit ce qu'il a voulu faire, pas ce qui est écrit.

- **Ce qu'on lui donne** : le chemin du dépôt, la branche de base, l'US avec ses critères et
  ses commentaires recopiés tels quels, et la consigne de vérifier chaque critère puis de
  signaler les bugs réels qu'il croise, avec un scénario concret pour chacun.
- **Ce qu'on ne lui donne pas** : le plan, les choix faits en route, ce qu'on pense avoir
  couvert. Pas de « vérifie que X marche » qui oriente la lecture.
- **Ce qu'on fait du retour** : le transmettre à l'utilisateur en entier. Un point contesté se
  discute avec lui, il ne disparaît pas du compte rendu.
- **Après chaque lot de corrections, une nouvelle relecture neuve** : le relecteur précédent
  connaît déjà le code et relirait les corrections avec ses propres attentes.
- Pour une PR minuscule (un libellé, une constante), la relecture se fait directement, et on
  le dit.

## Le circuit d'agents, pour une US de taille

Pour une US qui demande plus qu'une retouche, le développement peut lui aussi passer par des
agents neufs. La session principale garde le fil avec l'utilisateur et orchestre ; elle ne
reçoit que les comptes rendus, donc son contexte reste léger.

1. **Avec l'utilisateur** : l'US affinée dans récit.sh. Avant de la passer en `READY`, un
   **agent challengeur** neuf la reçoit seule, sans la conversation qui l'a produite, et
   cherche les trous : critère impossible à tester, cas limite oublié, mot ambigu ou employé
   dans deux sens, dépendance non dite. Ses questions reviennent à l'utilisateur, qui tranche ;
   l'US se met à jour (`updateStory`). Ensuite, un plan court écrit dans un fichier : choix techniques, fichiers touchés, hors périmètre, **contrat d'interface** (les
   signatures que tests et code partagent) et contraintes du dépôt (lanceur de tests, ce que
   la CI exécute, version des outils de la CI).
2. **Agent de tests** : il ne reçoit que les critères et le contrat, écrit les tests avant le
   code, et dit ce qui n'est pas testable.
3. **Agent de dev, dans un worktree** sur la branche de l'US : il reçoit l'US, le plan et les
   tests, fait passer les tests **sans les modifier** (un test qu'il juge faux se signale),
   puis tout ce que la CI vérifie, en local. Quand l'écran compte, il vérifie le parcours
   dans un vrai navigateur : des tests écrits depuis les critères vérifient les règles, pas
   leur branchement dans l'interface.
4. **Relecture** par un agent neuf, comme ci-dessus. Les corrections repartent vers l'agent de
   dev, puis une nouvelle relecture neuve.
5. **Commit, push, pull request**, CI suivie jusqu'au vert, compte rendu à l'utilisateur.
   Merge seulement avec son accord.

Le travail non committé du dossier de l'utilisateur n'est pas dans le worktree : le régler
avant de lancer. Une retouche se fait directement, sans circuit.

## Lien avec le code

- **Proposer les US à chaque évolution** : quand l'utilisateur demande une évolution, proposer
  d'abord d'écrire ou de mettre à jour les US, en une ligne, avant toute ligne de code. Il
  peut dire de s'en passer.
- **Nom de branche** : y mettre le ou les numéros d'US, en minuscules :
  `feat/us-12-mode-sombre`, `fix/us-14-15-dates`.
- **Commits** : référencer l'US à la fin de la description : `feat(theme): mode sombre (US-12)`.
- **Pull request** : citer les US dans la description, et laisser un commentaire sur chaque US
  avec le lien de la PR (`addComment`).
- **Déploiement** : un commentaire sur chaque US embarquée avec la version et l'environnement
  (« déployée en production, v1.4.0 »).

Les commentaires servent de journal : PR, déploiements, décisions prises en route. Pas de
détails d'implémentation, qui ont leur place dans le code ou la PR.

## Rédiger une US

- **En tant que** : un rôle précis (« gestionnaire de bien », pas « utilisateur »).
- **Je veux** : un besoin, pas une solution technique.
- **Afin de** : le bénéfice réel. S'il est impossible à formuler, c'est sans doute une tâche
  technique : le signaler.
- **Critères d'acceptation** : vérifiables, un comportement par critère, formulés pour être
  testés (« quand…, alors… »).
- **Priorité** : `MEDIUM` par défaut, `HIGH` seulement sur indication de l'utilisateur.
- Une US trop grosse pour une PR : proposer de la découper, avec les dépendances.
- Plusieurs US à créer : proposer la liste d'abord, créer après accord.

## Pièges de l'API

- **Les tags doivent exister** avant d'être assignés (`createStory`/`updateStory` échouent
  sinon, erreur `UNKNOWN_TAGS`). Appeler `listTags` d'abord et réutiliser l'existant ;
  `createTag` seulement pour un vrai nouveau thème, jamais une variante (`front` et
  `frontend`).
- **`blocks` et `blockedBy` remplacent la liste** dans `updateStory`. Pour ajouter une
  dépendance : `getStory`, fusionner, renvoyer la liste complète. Même prudence pour `tags`
  et `acceptanceCriteria`.
- **`storyPoints` ne se fixe qu'avec `updateStory`**, pas à la création.
- Le statut se change uniquement avec `updateStoryStatus`.
- Pas de suppression d'US : une US abandonnée passe en `CANCELLED`.
- **Les archivés sont masqués par défaut** dans `listProjects` et `listStories`. Pour un
  bilan complet ou une US introuvable, relancer avec `includeArchived: true`. Chaque élément
  porte `archivedAt` (null = actif).
- **Un projet archivé est en lecture seule** : toute écriture échoue en `PROJECT_ARCHIVED`.
  Ne pas le désarchiver de soi-même, le signaler.
- **Archiver une US** : `updateStory` avec `archived: true`, seulement en `DONE`, `PROD` ou
  `CANCELLED`. Une US archivée ne change de statut qu'en étant désarchivée dans la même
  requête.
- **Renommer un projet** qui changerait son slug échoue en `SLUG_CHANGE_NEEDS_CONFIRMATION`,
  sans rien modifier. Renvoyer avec `slug` = `currentSlug` pour garder l'adresse (cas par
  défaut), ou `proposedSlug` seulement si l'utilisateur veut la changer.
