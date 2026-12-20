Méthodes algorithmiques

1. Analyse statistique

Le premier programme analyse une liste de notes comprises entre 0 et 20.
Moyenne
La moyenne est obtenue en divisant la somme des notes
par le nombre total de notes.
Minimum et maximum
Le programme parcourt la liste pour determiner
la plus petite et la plus grande note.
Etendue
Etendue = Maximum - Minimum.
Variance
Variance = somme des carres des écarts a la moyenne / n.
Ecart-type
Ecart-type = racine carrée de la variance.
Médiane
Les notes sont d'abord triées dans l'ordre croissant.
Pour un effectif impair, la médiane est la valeur centrale.
Pour un effectif pair, elle est la moyenne des deux
valeurs centrales.
2. Tri par selection

Le tri par selection recherche le minimum de la partie
non triée et le place a sa position definitive.

Complexité temporelle : O(n^2).
3. Recherche dichotomique

La recherche dichotomique fonctionne sur une liste triée.

A chaque iteration :

1. Calculer l'indice du milieu.
2. Comparer la valeur du milieu a la valeur recherchée.
3. Conserver uniquement la moitie pertinente.
4. Continuer jusqu'à trouver la valeur ou épuiser la recherche.

Complexité temporelle : O(log n) pour la recherche
sur une liste déjà triée.

Le tri préalable reste en O(n^2).
4. Limites

* Les notes doivent être comprises entre 0 et 20.
* Le nombre de notes est limite a 100.
* Les données sont saisies manuellement.
* Les résultats sont affiches dans AlgoBox.

