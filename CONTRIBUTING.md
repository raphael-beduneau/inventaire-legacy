# Contribuer à inventaire-legacy

`main` est protégée : on n'y commite jamais directement.

## Chemin d'un changement

Issue → branche → Pull Request (PR) qui ferme l'issue → revue par l'autre membre du binôme → fusion.

## Branches

Format `<type>/<n°-issue>-<description>`, en minuscules avec des tirets.
Types : `feat`, `fix`, `docs`, `chore`. Exemple : `fix/15-stock-negatif`.

## Messages de commit

Format `<type>: <résumé à l'impératif>` (72 caractères maximum).
Exemple : `fix: refuser une sortie de stock supérieure à la quantité`.
Interdits : `fix`, `modifs`, `final` seuls. Un commit = un changement cohérent.

## Pull Requests

- La branche compile (`javac src/*.java`) et ne contient ni secret ni fichier généré (`target/`, `*.bak`).
- Description : ce qui change, pourquoi, `Closes #<n°>`. En cas de conflit résolu, dire ce que fait chaque version, laquelle est retenue et pourquoi.
- Une approbation de l'autre membre est obligatoire. Chaque commentaire de revue cite un endroit précis du diff (fichier, ligne).
- Pas de `--force` sur `main` ni sur une branche partagée.

## Secrets

Les secrets vont dans `.env` (ignoré) ; seul `.env.example`, sans valeur, est versionné. Si un secret est commité : le révoquer d'abord, puis prévenir le binôme (voir [AUDIT.md](AUDIT.md)).
