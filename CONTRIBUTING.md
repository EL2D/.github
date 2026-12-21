# Contribuer à un dépôt EL2D

Ces règles valent pour tous les dépôts de l'organisation EL2D. Si un dépôt a ses propres consignes
(`CONTRIBUER.md`, `CONTRIBUTING.md` ou `AGENTS.md`), ce sont elles qui priment.

## Le principe

`main` est la version de référence : on n'y travaille jamais directement. Toute modification passe par une
**branche** puis une **demande de fusion** (pull request, « PR »).

## Avant de commencer

- Un compte GitHub avec la double authentification activée (exigée par l'organisation).
- L'accès au dépôt : le demander au service informatique.
- `git` sur le poste. Si tu travailles avec Claude Code, il sait faire toutes les étapes ci-dessous.

## Proposer une modification

```bash
git switch main
git pull                          # partir de la version à jour
git switch -c ajout-export-csv    # une branche par sujet, nom court et parlant
# … modifier, essayer …
git add <fichiers>
git commit -m "Ajoute l'export CSV des interventions"
git push -u origin ajout-export-csv
```

Puis, sur GitHub : ouvrir la PR vers `main` et remplir le modèle proposé (ce qui change, pourquoi, comment l'essayer).

## Pendant la relecture

- Chaque retouche est un nouveau commit sur la même branche : la PR se met à jour toute seule.
- Si `main` a avancé entre-temps, le bouton **Update branch** de la PR remet ta branche à jour.

## La fusion

- Seule la fusion **Squash and merge** est proposée : toute la PR devient un seul commit sur `main`, dont le message
  reprend **le titre et la description de la PR**. Soigne-les, ce sont eux qui restent dans l'historique.
- La branche est supprimée automatiquement après la fusion.

## Règles

1. **Une PR = un sujet**, de taille raisonnable.
2. **Rien de secret ni de personnel dans un commit** : ni mot de passe, clé ou jeton, ni fichier `.env`, ni donnée
   réelle de salarié ou de client. En cas d'erreur, prévenir tout de suite le service informatique : supprimer le
   fichier ne suffit pas, il reste dans l'historique.
3. **Jamais de `git push --force` sur `main`**, jamais de travail directement sur `main`.
4. Si le dépôt a des tests, ils passent avant de demander la fusion.
