J1 : 
Q2 :
- Premier problème : Branche non fusionnée 
Localisation : branche arrondi – commit 7146a66 - commentaire “ça marche ???” 
Pourquoi c'est un problème : Les modifications sur les arrondis ne sont pas presentes dans le main 
Ce qui devait être fait : il faut vérifier les modifications effectuées puis fusionner dans main avec un pull request apres validation. 

- Deuxième problème : Branche non fusionnée 
Localisation : branche nouvelle-tva - commit  d7a8c7e – commentaire “taux” 
Pourquoi c'est un problème : Le changement du taux de tva n’a pas été integre dans main 
Ce qui devait être fait : il faut vérifier les calculs de la tva auprès du commanditaire et intégrer les modifications avec un pull request apres validation 

- Troisième problème : Travail provisoire 
Localisation : branche test-marc – commit 5f59597- commentaire “wip” (Work in progress” 
Pourquoi c'est un problème : les modifications sur cette branche sont encore en cours et non achevées pour ne pas injecter dans la branche main du code instable au moment de la fusion et on ne sait pas ce que modifie ce commit et pourquoi 
Ce qui devait être fait : Il faut terminée les modifications et les tests avant la fusion avec le main et renommer le commit pour expliquer ce qu’il fait 

- Quatrième problème : Travail par tester 
Localisation : branche arrondi – commit 7146a66 - commentaire “ça marche ???” 
Pourquoi c'est un problème : Le code est peut-être terminé mais les tests ne sont pas terminés donc comme au problème précédent, pour ne pas injecter dans la branche main du code instable au moment de la fusion et on ne sait pas ce que modifie ce commit et pourquoi 
Ce qui devait être fait : Il faut terminée les tests avant la fusion avec le main et renommer le commit pour exliquer ce qu’il fait 

- Cinquième problème : Confusion dans les commentaires des commits 
Localisation : branche main – commit 0653791 et 6a4f87a - commentaire “final” et “final VRAI” 
Pourquoi c'est un problème : on ne sait pas ce que modifie ce commit et pourquoi, les messages final et final VRAI ne sont pas clair, il ne disent pas ce qui à été modifié ou pourquoi 
Ce qui devait être fait : Il faut renommer les commits pour exliquer ce qu’ils font et pourquoi pour empêcher la confusion 

Sixieme probleme : risques de modifications incompatibles 
Localisation :  entre les branches arrondi, nouvelle tva et test-marc - commit 7146a66, d7a8c7e et 5f59597   
Pourquoi cest un probleme : les trois branches partent du même commit et pourraient donc modifier les mêmes lignes de code. 
Ce qui devait etre fait : comparer les modifications, documenter notre prédiction dans journal.md, résoudre le conflit par pull request en justifiant le choix metier , puis il faut tester le resultat. 

Q3 :
## Si le dépôt avait déjà été public
1. Révoquer et régénérer le secret en premier : un secret public est compromis, la purge ne suffit pas car il à déja été publié
2. Remplacer le secret par un nouveau secret valide
3. Force-push de toutes les branches et tags, puis demander au support de la plateforme de purger les caches et refs cachées (refs/pull/*).
4. Vérifier PR, issues, wiki, releases, logs de CI, paquets et images publiés.
5. Activer le secret scanning et la push protection sur la plateforme.
6. Revoir les droits (rôle minimum utile) à chaque départ.
7. Prévenir l'équipe : re-clone obligatoire, aucun re-merge d'anciennes branches. Forks et clones existants gardent l'ancien historique.

