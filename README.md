# inventaire-legacy

AGRIODOS Jonathan BEDUNEAU Raphael

Petite application Java de gestion de panier et de stock, reprise d'un dépôt existant et
remise en état dans le cadre du TP 06 (module CI/CD). La version `1.0.0` est en cours de préparation.

## Ce que contient le projet

| Fichier | Rôle |
|---|---|
| `src/Panier.java` | Cumule des prix hors taxes (`ajouter`) et calcule le total TTC (`totalTtc`). Contient un `main` de démonstration. |
| `src/Stock.java` | Gère une quantité en stock : `entrer`, `sortir` (refuse une sortie supérieure au stock) et `quantite`. |

Les données utilisées sont factices.

## Prérequis

- JDK 17 ou plus récent (`javac -version`)
- Pas de Maven ni de Gradle : le projet se compile avec `javac`.

## Compiler et lancer

```bash
git clone <url-du-depot>
cd inventaire-legacy

javac -d target src/*.java     # compile vers target/ (ignoré par git)
java -cp target Panier         # lance la démonstration du panier
```

Il n'y a pas encore de tests automatisés.

## Configuration

Les variables prévues pour le service de paiement sont listées dans `.env.example`, sans valeur :

```bash
cp .env.example .env
```

| Variable | Rôle |
|---|---|
| `PAIEMENT_API_URL` | Adresse de l'API de paiement |
| `PAIEMENT_API_KEY` | Clé d'accès à l'API de paiement |

`.env` est dans `.gitignore` : ne le commite jamais. Un secret ne doit pas figurer dans le code, les commits ou les issues.

## Contribuer

Les règles (nommage des branches, format des messages de commit, Pull Requests) sont dans
[CONTRIBUTING.md](CONTRIBUTING.md). En résumé : une issue par chantier, une branche, une Pull
Request revue par l'autre membre du binôme. `main` est protégée.

Installe aussi le hook anti-secrets une fois :

```bash
pip install pre-commit && pre-commit install
```

L'audit du dépôt repris et la procédure en cas de secret commité sont dans [AUDIT.md](AUDIT.md).

## Licence

Voir [LICENSE](LICENSE).
