# Analyse statistique de notes avec AlgoBox

Projet réalisé dans le cadre du TP CN3.

Auteur : Mathis Arilant  
Compte GitHub : dacoastaman  
Version du projet : v1.0.1

Dépôt GitHub : https://github.com/dacoastaman/algobox-analyse-notes

Version à télécharger : https://github.com/dacoastaman/algobox-analyse-notes/releases/tag/v1.0.1

## 1. Présentation du projet

Ce projet consiste à réaliser deux programmes avec AlgoBox pour travailler sur une liste de notes comprises entre 0 et 20.

Le premier programme permet de calculer plusieurs indicateurs statistiques, comme la moyenne, la médiane ou encore l'écart-type.

Le deuxième programme permet de rechercher une note dans une liste après l'avoir triée.

Le projet a été suivi avec Git et GitHub afin de conserver les différentes modifications effectuées au cours du développement.

## 2. Fonctionnalités

### Programme analyse_notes.algo

Ce programme permet de :

- Saisir entre 1 et 100 notes.
- Vérifier que chaque note est comprise entre 0 et 20.
- Calculer la moyenne, le minimum, le maximum et l'étendue.
- Calculer la variance et l'écart-type.
- Déterminer le nombre et le pourcentage d'étudiants ayant obtenu au moins 10.
- Répartir les notes selon les différentes mentions.
- Trier les notes dans l'ordre croissant.
- Calculer la médiane.

### Programme recherche_note.algo

Ce deuxième programme permet de :

- Saisir une liste de notes.
- Trier les notes dans l'ordre croissant.
- Rechercher une note grâce à la recherche dichotomique.
- Afficher la position de la note si elle est présente.
- Indiquer le nombre d'itérations nécessaires à la recherche.

## 3. Organisation des fichiers

Le dépôt contient les éléments suivants :

- README.md : présentation du projet et instructions d'utilisation.
- src/analyse_notes.algo : programme d'analyse statistique.
- src/recherche_note.algo : programme de recherche dichotomique.
- docs/methodes.md : explications des méthodes utilisées.
- tests/validation.md : résultats des tests.
- captures/ : captures d'écran des programmes exécutés.

## 4. Outils utilisés

AlgoBox a été utilisé pour écrire et tester les deux programmes.

Git permet d'enregistrer les modifications apportées aux fichiers et de consulter leur historique.

GitHub permet de conserver le projet en ligne et de retrouver ses différentes versions.

PowerShell a été utilisé pour exécuter les commandes Git sous Windows.

## 5. Installation et exécution

Pour utiliser les programmes, il faut d'abord installer AlgoBox.

Site officiel : https://www.xm1math.net/algobox/

Il faut ensuite télécharger le projet depuis GitHub ou le récupérer avec la commande suivante :

git clone https://github.com/dacoastaman/algobox-analyse-notes.git

Une fois le projet téléchargé :

1. Ouvrir AlgoBox.
2. Cliquer sur Fichier, puis Ouvrir.
3. Sélectionner le fichier analyse_notes.algo ou recherche_note.algo dans le dossier src.
4. Cliquer sur Tester l'algorithme.
5. Cliquer sur Lancer l'algorithme.
6. Saisir les valeurs demandées et consulter les résultats.

Pour les notes décimales, il faut utiliser un point, par exemple 14.5.

## 6. Tests réalisés

### Test du programme d'analyse statistique

Cinq notes ont été utilisées pour vérifier les calculs :

10, 12, 14, 16, 18

Résultats obtenus :

- Moyenne : 14/20
- Minimum : 10/20
- Maximum : 18/20
- Étendue : 8
- Médiane : 14/20
- Écart-type : environ 2,83
- Taux de réussite : 100 %

L'algorithme a correctement calculé les résultats et s'est terminé sans erreur lors du test.

### Test du programme de recherche dichotomique

Huit notes ont été utilisées :

14.5, 8, 12, 16.5, 9.5, 11, 18, 10.5

Après le tri, la liste obtenue est :

8, 9.5, 10.5, 11, 12, 14.5, 16.5, 18

La recherche de la note 16.5 a donné les résultats suivants :

- Note trouvée à la position 7.
- Nombre d'itérations : 3.
- Nombre maximal théorique d'itérations affiché : 4.

Le programme a correctement retrouvé la note recherchée.

Les captures des deux exécutions sont disponibles dans le dossier captures.

## 7. Suivi du projet avec GitHub

Le développement du projet a été enregistré à travers plusieurs commits.

Les principales étapes ont été :

1. Création de la structure du projet et saisie des notes.
2. Ajout des calculs statistiques et de la recherche dichotomique.
3. Réalisation des tests et ajout des captures d'écran.
4. Rédaction des explications sur les méthodes utilisées.
5. Finalisation de la documentation et du README.
6. Amélioration de la présentation des documents.

L'historique complet est disponible sur GitHub :

https://github.com/dacoastaman/algobox-analyse-notes/commits/main

## 8. Conclusion

Ce projet m'a permis de mettre en pratique plusieurs notions d'algorithmique avec AlgoBox, notamment les boucles, les conditions, les listes, le tri et la recherche dichotomique.

J'ai également appris à utiliser Git et GitHub pour enregistrer les différentes étapes de développement et conserver une version du projet accessible en ligne.

Les deux programmes ont été testés avec plusieurs notes et les résultats obtenus correspondent aux calculs attendus.
