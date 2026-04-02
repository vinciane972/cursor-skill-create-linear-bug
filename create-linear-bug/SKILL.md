---
name: create-linear-bug
description: Crée un ticket Linear de type bug à partir d'une investigation de bug (skill bug-investigation). À utiliser après une investigation pour remonter le bug dans Linear avec le contexte, les UUIDs, les verbatims Slack et les étapes de reproduction.
---

# Create Linear Bug

Crée une issue Linear structurée à partir d'une session d'investigation de bug.

## Étape 1 — Lire la session d'investigation

Lire le fichier de session dans `bug-investigation/sessions/YYYY-MM-DD-<slug>.md`.

En extraire :
- **Titre** : description courte du bug (5-8 mots)
- **Description du bug** : comportement observé vs attendu
- **Contexte** : ADV et BNF concernés (nom + UUID), interventions impactées (ID Ximi)
- **Verbatims** : liens Slack mentionnés dans la session
- **Comment reproduire** : étapes identifiées lors de l'investigation
- **Captures d'écran** : liens ou fichiers mentionnés, sinon "Non disponible"
- **Piste de solution métier** : proposition niveau PM si elle peut être inférée, sinon "À définir"

## Étape 2 — Présenter le ticket pour validation

Afficher le ticket complet tel qu'il sera créé dans Linear et attendre la confirmation.

## Étape 3 — Créer le ticket dans Linear

Utiliser le MCP `user-linear`, outil `save_issue`.

Si le nom de l'équipe n'est pas connu, appeler `list_teams` pour le découvrir avant.

Paramètres à passer :
- `title` : titre court du bug
- `team` : nom ou ID de l'équipe
- `description` : corps du ticket en Markdown (voir template ci-dessous)

## Template du corps du ticket

```markdown
## Description du bug
[Ce qui se passe — comportement observé vs attendu]

## Contexte
- **ADV concernés** : [Nom] — UUID : `xxx`
- **BNF concernés** : [Nom] — UUID : `xxx`
- **Interventions impactées** : ID Ximi `xxx`, `xxx`

## Verbatims
- [Message Slack](url)

## Comment reproduire ?
1. ...
2. ...
- **Résultat attendu** : ...
- **Résultat obtenu** : ...

## Capture écran
[Lien ou "Non disponible"]

## Piste de solution métier
[Proposition PM ou "À définir"]
```

## Notes

- La piste de solution métier est optionnelle : si rien n'est évident dans l'investigation, mettre "À définir"
- Ne pas inclure de solution technique dans le ticket
- Si certaines infos sont absentes de la session (ex. pas de verbatim Slack), laisser la section avec "Non disponible" ou l'omettre
