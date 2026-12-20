algobox-analyse-notes

Analyseur statistique de notes universitaires et outil de recherche dichotomique développés avec AlgoBox et versionnés avec Git / GitHub dans le cadre du TP CN3.

- Auteur : Mathis Arilant (dacoastaman)
- Version figée : v1.0.0
- Dépôt GitHub : https://github.com/dacoastaman/algobox-analyse-notes


1. Contexte et objectifs

Ce projet met en pratique un workflow complet de gestion de versions (Git/GitHub) appliqué à un problème algorithmique : l'analyse statistique d'une promotion de notes sur 20 et la recherche efficace d'une note après tri.

Objectifs :
- Concevoir des algorithmes lisibles, commentés et robustes (validation systématique des entrées utilisateur).
- Implémenter manuellement les structures de calcul et de tri (sans boîtes noires) afin de maîtriser leur complexité temporelle.
- Suivre l'évolution du projet à travers au moins 5 commits significatifs, une documentation claire et une release figée v1.0.0.

2. Fonctionnalités réalisées

src/analyse_notes.algo (programme principal)
1. Saisie contrôlée du nombre d'étudiants n (entier dans [1 ; 100]) et de chaque note dans [0 ; 20] via boucles TANT_QUE.
2. Indicateurs de base : moyenne arithmétique, minimum, maximum et étendue.
3. Indicateurs de dispersion et de réussite : variance, écart-type, nombre et pourcentage d'admis .
4. Répartition par mentions : Ajourné, Passable, Assez bien, Bien, Très bien.
5. Tri par sélection en ordre croissant, affichage du classement et calcul exact de la médiane (cas n pair et n impair).

src/recherche_note.algo (module complémentaire)
1. Saisie contrôlée des n notes et tri par sélection préalable.
2. Recherche dichotomique d'une note cible : affiche la position (indicée de 1 à n) ou son absence.
3. Compteur d'itérations comparé à la borne théorique maximale


3. Arborescence du dépôt

text
algobox-analyse-notes/
 README.md
 src/
   analyse_notes.algo     ; Analyse statistique complète, tri et médiane
   recherche_note.algo    ; Tri par sélection et recherche dichotomique

4. Technologies utilisées

- AlgoBox : rédaction, test et exécution des algorithmes (.algo, format XML UTF-8).
- Git (CLI sous PowerShell / Windows) : gestion des versions, historique des commits et tags annotés.
- GitHub : hébergement distant du dépôt, suivi de l'historique et publication de la release v1.0.0.


5. Comment ouvrir et exécuter les programmes

Prérequis
- Installer AlgoBox (Windows, macOS ou Linux) depuis le site officiel : https://www.xm1math.net/algobox/

Étapes d'exécution
1. Cloner le dépôt (ou télécharger l'archive de la release v1.0.0) :
  bash
   git clone https://github.com/dacoastaman/algobox-analyse-notes.git
  
2. Lancer AlgoBox.
3. Cliquer sur Fichier → Ouvrir, puis sélectionner :
   - src/analyse_notes.algo pour l'analyse statistique complète, ou
   - src/recherche_note.algo pour la recherche dichotomique.
4. Cliquer sur Tester l'algorithme (menu en bas à droite ou bouton dédié).
5. Dans la nouvelle fenêtre de test, cliquer sur Lancer l'algorithme.
6. Saisir les valeurs demandées (utiliser le point . pour les décimales, ex. 14.5) puis lire les résultats affichés dans la console.
Astuce : AlgoBox peut également exécuter l'algorithme en mode *Pas à pas* pour observer l'évolution des variables (i, j, gauche, droite, milieu, etc.).


6. Jeux d'essai de référence

Test 1 : src/analyse_notes.algo (n = 8, pair)
Entrées : 14.5, 8, 12, 16.5, 9.5, 11, 18, 10.5

 Indicateur  Valeur attendue 
 Moyenne  12.5 / 20
 Minimum / Maximum / Étendue  8 / 18 / 10 
 Variance / Écart-type  10.75 / 3.28 
 Admis (>10)  6 sur 8 (75 %) 
 Mentions (Aj / P / AB / B / TB)  2 / 2 / 1 / 1 / 2 
 Notes triées  8  9.5  10.5  11  12  14.5  16.5  18 
 Médiane  11.5 / 20 

Test 2 : src/recherche_note.algo (n = 8, même liste)
- Recherche de 16.5 : trouvée à la position 7 en 3 itérations (borne théorique max : 4).
- Recherche de 13 : absente de la liste détectée en 3 itérations (borne théorique max : 4).


7. Historique des versions (commits clés)

1. feat : structure initiale du projet et saisie controlee des notes
2. feat : calcul de la moyenne, du minimum, du maximum et de l'etendue
3. feat : ajout variance, écart-type, taux de réussite et mentions
4. feat : tri par selection et calcul de la médiane
5. feat : ajout de la recherche dichotomique dans src/recherche_note.algo
6. docs : finalisation du README et commentaires complets du code

Documentation complémentaire

Les explications mathématiques et algorithmiques
sont disponibles dans docs/methodes.md.

Validation

Les tests de reference sont documentes
dans tests/validation.md.

Les captures des executions réussies sont disponibles
dans le dossier captures/ :

- analyse_notes.png
- recherche_note.png

Organisation du projet

- src/ : programmes AlgoBox
- docs/ : explications des algorithmes
- tests/ : jeux d'essai et validation
- captures/ : preuves d'éxecution

Version

Version de remise prévue : v1.0.0.

