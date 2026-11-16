# récit.sh pour les agents de code

[récit.sh](https://recit.sh) est l'outil de user stories que vous n'avez jamais besoin d'ouvrir : votre agent de code les lit, les écrit et fait avancer leur statut au fil de la branche, de la pull request et du déploiement.

Ce dépôt contient ce qu'il faut pour brancher votre agent :

- la configuration du **serveur MCP** de récit.sh, qui donne les outils ;
- le **skill** [`skills/recit-sh/SKILL.md`](skills/recit-sh/SKILL.md), qui donne la méthode. Sans lui, l'agent sait créer des stories ; avec lui, il les fait avancer tout seul.

## 1. Créer une clé API

Connectez-vous sur [recit.sh](https://recit.sh), ouvrez les paramètres (l'engrenage en haut à droite), onglet **Clés API**, puis **Créer**. La clé commence par `usm_` et ne s'affiche qu'une fois.

## 2. Brancher le serveur MCP

### Claude Code

```bash
claude mcp add recit-sh https://recit.sh/mcp \
  -t http --scope user \
  -H "X-Api-Key: usm_votre_cle"
```

Vérifiez avec `claude mcp list` : la ligne `recit-sh` doit afficher `Connected`.

### Autres clients MCP (Cursor...)

Le serveur parle MCP en HTTP (Streamable HTTP). Dans la configuration `mcpServers` de votre client :

```json
{
  "mcpServers": {
    "recit-sh": {
      "type": "http",
      "url": "https://recit.sh/mcp",
      "headers": {
        "X-Api-Key": "usm_votre_cle"
      }
    }
  }
}
```

## 3. Installer le skill (Claude Code)

```bash
mkdir -p ~/.claude/skills/recit-sh
curl -fsSL https://raw.githubusercontent.com/emahuet/recit-sh/main/skills/recit-sh/SKILL.md \
  -o ~/.claude/skills/recit-sh/SKILL.md
```

Pour un autre agent, recopiez le contenu du skill dans ses instructions (`AGENTS.md`, règles du projet...).

## Ce que fait le skill

| Événement | Statut de l'US |
|---|---|
| Création de la branche | `IN_PROGRESS` |
| Ouverture de la pull request | `REVIEW` |
| Merge, après votre relecture | `DONE` |
| Déploiement en préproduction | `VALIDATION` |
| Déploiement en production | `PROD` |

La relecture et le merge restent entre vos mains : l'agent ne passe jamais une story en `DONE` sans vous.

## Outils du serveur MCP

| Outil | Rôle |
|---|---|
| `listProjects`, `createProject`, `updateProject` | Projets (archivage compris) |
| `listTags`, `createTag` | Tags d'un projet |
| `listStories`, `getStory`, `createStory`, `updateStory` | User stories |
| `updateStoryStatus` | Seul moyen de changer un statut |
| `listComments`, `addComment`, `deleteComment` | Commentaires, le journal de la story |

## Exemples

```
> Quelles stories sont en cours sur ce projet ?
> Écris les US pour l'export CSV des factures
> Prends l'US-42
> On déploie la v1.4.0 en prod
```

## Licence

MIT
