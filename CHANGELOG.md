# Changelog

Toutes les modifications notables de ce projet sont documentées dans ce fichier.

## [1.0.0] - 2026-12-18

### Ajouté
- Documentation de base du projet : `README.md`, `CONTRIBUTING.md`, `LICENSE`, `AUDIT.md`, `journal.md`.
- Fichiers de configuration : `.gitignore` et `.env.example`.
- Mise en place de l'organisation GitHub (protection de `main`, milestone `v1.0.0`, issues et board Projects).
- Règle d'arrondi à 2 décimales sur le calcul du montant TTC (`Panier.totalTtc()`).

### Modifié
- Mise à jour du taux de TVA de 20 % (`1.20`) à 5,5 % (`1.055`) dans `src/Panier.java`.
- Renommage et structuration des branches de travail selon la convention (`feat/...`, `fix/...`, `chore/...`).

### Corrigé
- Résolution du conflit de fusion entre `feat/10-arrondi-total-ttc` et `fix/10-taux-tva` dans `src/Panier.java` (combinaison du nouveau taux de TVA et de l'arrondi à 2 décimales).

### Supprimé
- Nettoyage des fichiers générés ou parasites (`target/`, `src/Panier.java.bak`, `notes.txt`).
