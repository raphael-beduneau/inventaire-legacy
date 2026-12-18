J1 :
1 - le hash du premier commit est d3629ba550d4d474afb1741b0c348c65e0ca5a69
J2: 
## Renommage des branches (issue #10)
- arrondi -> feat/6-arrondi-total-ttc
- nouvelle-tva -> fix/5-taux-tva
- test-marc : supprimée (issue #3)

## Anciens commits : noms conformes (issue #8)
Ces commits sont publiés sur main : ils ne sont pas réécrits (les hash changeraient,
le force-push est bloqué par la protection et le clone du binôme serait cassé).
Chaque ligne donne le nom qu'ils auraient dû porter selon CONTRIBUTING.md.

| Hash | Message d'origine | Nom conforme |
|---|---|---|
| d3629ba | init | feat: ajouter la classe Panier et le calcul du total TTC |
| 2219378 | modifs | feat: ajouter la classe Stock (entrer, sortir, quantite) |
| c0683a2 | fix 2 | chore: ajouter target/Panier.class et Panier.java.bak |
| e2a8518 | final | fix: refuser une sortie de stock supérieure à la quantité |
| 08d15f3 | final VRAI | docs: ajouter notes.txt avec les tâches restantes |
| 44b9e0b | Etape 4 - TP 06 - Terminée | docs: ajouter README, CONTRIBUTING, LICENSE et AUDIT |
| 4896f88 | chore:suppression de dépot propre | chore: retirer depot-propre du dépôt |
| e78668a | documentation:renommer les branches | docs: renommer les branches |
| 2897bb2 | ça marche ??? | feat: arrondir le total TTC à deux décimales |

J3 :
## 18/12/2026 — 13h53 — Prédiction de conflit (arrondi vs nouvelle-tva)

### Ce que nous pensons voir
En inspectant le diff de nouvelle-tva sur src/Panier.java, la méthode totalTtc() passe de :
- return total * 1.20;
à :
- return total * 1.055; (passage du taux de TVA de 20 % à 5,5 %).

Comme la branche arrondi touche probablement la même ligne dans totalTtc() pour ajouter un arrondi sur le montant TTC, la fusion des deux branches dans main va probablement provoquer un conflit de fusion sur cette ligne précise.

### Laquelle des deux versions doit l'emporter ?
*Aucune des deux versions seule ne doit écraser l'autre* : il faudra généralement combiner les deux modifications métier (appliquer l'arrondi prévu par arrondi tout en conservant le nouveau taux de TVA de nouvelle-tva, soit 1.055, après validation du taux applicable).
