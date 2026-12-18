# Retour d'expérience (REX) — Jonathan

**Projet :** `inventaire-legacy` (Milestone `v1.0.0`)
**Binôme :** Jonathan & Raphaël

## 1. Ce qui s'est bien passé
- La mise en place de la protection de branche sur `main` (Pull Request + 1 approbation) nous a forcés à travailler proprement et à relire nos changements avant fusion.
- L'utilisation des issues, des labels (`documentation`, etc.) et du board GitHub Projects a permis de suivre facilement l'avancement du TP.
- La rédaction en amont de la prédiction dans `journal.md` avant la fusion des branches `arrondi` et `nouvelle-tva` a rendu la résolution du conflit beaucoup plus claire.

## 2. Difficultés rencontrées & comment nous les avons résolues
- **Branches renommées :** la branche `nouvelle-tva` n'existait plus sur `origin` car elle avait été renommée en `fix/10-taux-tva` (et `arrondi` en `feat/10-arrondi-total-ttc`). Un `git fetch --prune origin` suivi d'un `git branch -a` a permis de retrouver les bons noms.
- **Marqueur de conflit résiduel :** lors de la résolution du conflit dans `src/Panier.java`, une ligne `origin/fix/10-taux-tva` était restée et bloquait la compilation (`javac src/*.java`). Le nettoyage complet du fichier a réglé l'erreur.
- **Fichiers compilés `.class` :** la commande `javac` avait généré `src/Panier.class` et `src/Stock.class` non suivis ; nous les avons supprimés au lieu de les ajouter au commit.
- **Commit sur `main` en local :** le commit de `RELEASE_NOTES.md` s'est retrouvé à la fois sur `main` et sur la branche de docs en local, ce qui a demandé de recaler `main` sur `origin/main` après avoir poussé la branche.

## 3. Ce que je retiens pour la suite
- Toujours vérifier la branche active (`git branch`) et les fichiers concernés (`git status`) avant de lancer `git add` ou `git commit`.
- Ne jamais utiliser `git add .` à l'aveugle après une compilation.
- Documenter clairement chaque Pull Request (et y lier l'issue avec `Closes #...`) fait gagner du temps à la relecture.
