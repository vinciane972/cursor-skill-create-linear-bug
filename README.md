# Skill Cursor — Create Linear Bug

Skill Cursor qui guide l’agent pour créer une issue **Linear** de type bug à partir d’un fichier de session d’investigation (format Markdown, champs structurés).

## Prérequis

- [Cursor](https://cursor.com) avec les **Agent Skills** activées.
- Un serveur **MCP Linear** configuré dans Cursor, exposant au minimum :
  - `save_issue` (création d’issue),
  - `list_teams` (liste des équipes Linear).
- Une clé API / OAuth Linear valide pour votre workspace (configurée dans les réglages MCP, **pas** dans ce dépôt).

## Installation

```bash
git clone https://github.com/vinciane972/cursor-skill-create-linear-bug.git
cp -r cursor-skill-create-linear-bug/create-linear-bug ~/.cursor/skills/
```

- **Skill globale** (tous les projets) : `~/.cursor/skills/create-linear-bug/`
- **Skill projet** : copier le dossier `create-linear-bug/` dans `<votre-projet>/.cursor/skills/` pour la versionner avec l’équipe.

Redémarrer Cursor si la skill n’apparaît pas.

## Dépendance métier : fichier de session

La skill suppose une session au chemin :

`bug-investigation/sessions/YYYY-MM-DD-<slug>.md`

Ce format correspond typiquement à une skill *bug-investigation* (structure PM). Si votre workspace utilise un autre arborescence, **éditez** `create-linear-bug/SKILL.md` (section « Étape 1 ») pour pointer vers votre chemin.

## Nom du serveur MCP Linear

La skill référence le MCP sous le nom `user-linear` (configuration locale type Cursor).

Si votre serveur s’appelle autrement dans les réglages MCP :

- alignez le nom côté configuration pour qu’il corresponde, **ou**
- remplacez `user-linear` dans `SKILL.md` par l’identifiant affiché pour votre serveur Linear.

## Utilisation

Après une investigation de bug, attacher ou mentionner cette skill et fournir le fichier de session concerné. L’agent doit présenter le ticket puis, après validation, créer l’issue dans Linear.

## Licence

MIT — voir [LICENSE](LICENSE).
