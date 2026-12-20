# Methodes algorithmiques

## 1. Analyse statistique

Le premier programme analyse une liste de notes comprises entre 0 et 20.

### Moyenne
La moyenne est obtenue en divisant la somme des notes
par le nombre total de notes.

### Minimum et maximum
Le programme parcourt la liste pour determiner
la plus petite et la plus grande note.

### Etendue
Etendue = Maximum - Minimum.

### Variance
Variance = somme des carres des ecarts a la moyenne / n.

### Ecart-type
Ecart-type = racine carree de la variance.

### Mediane
Les notes sont d'abord triees dans l'ordre croissant.
Pour un effectif impair, la mediane est la valeur centrale.
Pour un effectif pair, elle est la moyenne des deux
valeurs centrales.

## 2. Tri par selection

Le tri par selection recherche le minimum de la partie
non triee et le place a sa position definitive.

Complexite temporelle : O(n^2).

## 3. Recherche dichotomique

La recherche dichotomique fonctionne sur une liste triee.

A chaque iteration :
1. Calculer l'indice du milieu.
2. Comparer la valeur du milieu a la valeur recherchee.
3. Conserver uniquement la moitie pertinente.
4. Continuer jusqu'a trouver la valeur ou epuiser la recherche.

Complexite temporelle : O(log n) pour la recherche
sur une liste deja triee.

Le tri prealable reste en O(n^2).

## 4. Limites

- Les notes doivent etre comprises entre 0 et 20.
- Le nombre de notes est limite a 100.
- Les donnees sont saisies manuellement.
- Les resultats sont affiches dans AlgoBox.

