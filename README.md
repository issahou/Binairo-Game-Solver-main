# Binairo Game Solver (Takuzu / Binero)

Un solveur et jeu interactif en Java pour le **Binairo** (également connu sous les noms de **Takuzu** ou **Binero**), un puzzle logique dont le but est de remplir une grille avec des 0 et des 1 tout en respectant des contraintes spécifiques.

Ce projet implémente une approche par **Problème de Satisfaction de Contraintes (CSP)** avec une **recherche par backtracking**, enrichie par de multiples heuristiques et techniques de propagation de contraintes (MRV, Degré, LCV, AC-3, AC-4, Forward Checking).

---

## Table des Matières

- [Captures d'Écran](#captures-décran)
- [Règles du Jeu](#règles-du-jeu)
- [Fonctionnalités](#fonctionnalités)
- [Structure du Projet](#structure-du-projet)
- [Technologies Utilisées](#technologies-utilisées)
- [Compilation et Exécution](#compilation-et-exécution)
- [Utilisation](#utilisation)
  - [Mode Console](#mode-console)
  - [Mode GUI](#mode-gui)
- [Détails du Solveur CSP](#détails-du-solveur-csp)
- [Métriques de Performance](#métriques-de-performance)

---

## Captures d'Écran

### Interface Graphique (GUI)

![Interface principale de l'application Binairo](image/image1.png)

*Interface graphique Swing avec la grille, les options de configuration et les contrôles.*

### Résolution IA et Métriques

![Résolution automatique avec métriques de performance](image/image2.png)

*Exemple de résolution automatique par l'IA avec affichage des métriques de performance (temps de résolution, nœuds explorés).*

---

## Règles du Jeu

Le Binairo se joue sur une **grille N×N** (N pair, ≥ 4). La grille doit être remplie avec des **0** et des **1** en respectant trois règles :

| Règle | Description |
|-------|-------------|
| **R1 (Pas de Triplés)** | Pas plus de deux chiffres identiques ne peuvent apparaître côte à côte horizontalement ou verticalement. |
| **R2 (Équilibre)** | Chaque ligne et chaque colonne doit contenir exactement **N/2 zéros** et **N/2 uns**. |
| **R3 (Unicité)** | Deux lignes ou deux colonnes ne peuvent pas être identiques. |

---

## Fonctionnalités

- **Deux Modes de Jeu :**
  - **Mode Manuel** – Résolvez le puzzle vous-même avec validation des règles en temps réel.
  - **Solveur IA** – Laissez le solveur CSP trouver une solution automatiquement.
- **Création de Grille :**
  - **Saisie manuelle** – Entrez les indices case par case.
  - **Génération aléatoire** – Générez automatiquement un puzzle avec ~20% d'indices.
  - **Exemples prédéfinis** – Exemples intégrés pour les grilles 6×6, 8×8 et 10×10.
- **Solveur CSP avec Multiples Heuristiques :**
  - **MRV** (Minimum Remaining Values) – Choisir la variable la plus contrainte en premier.
  - **Heuristique de Degré** – Départage par le nombre de voisins non assignés.
  - **LCV** (Least Constraining Value) – Ordonner les valeurs selon le moins d'options éliminées.
  - **AC-3** (Arc Consistency 3) – Prétraitement pour réduire les domaines.
  - **AC-4** (Arc Consistency 4) – Variante optimisée du prétraitement.
  - **Forward Checking (FC)** – Propager les contraintes après chaque assignation.
- **Interface Graphique Interactive** construite avec Java Swing.
- **Système d'Aide** – Obtenez des suggestions de coups forcés via l'inférence locale.
- **Sauvegarde/Chargement** – Sauvegardez et reprenez vos parties via sérialisation.
- **Métriques de Performance** – Affiche le temps de résolution et le nombre de nœuds explorés.

---

## Structure du Projet

```
src/main/java/com/lsiproject/app/
├── Main.java              # Point d'entrée console
├── BinairoGUI.java        # Interface graphique Swing
├── BinairoGrid.java       # Représentation de la grille & vérification des contraintes (R1, R2, R3)
├── BinairoSolver.java     # Solveur CSP avec backtracking & heuristiques
├── BinairoAssignment.java # Représente une assignation de cellule (ligne, colonne, valeur)
├── CellAssignment.java    # Classe abstraite de base pour les assignations
├── CSPSearchBase.java     # Classe abstraite de base pour la recherche
├── GridState.java         # Classe de base sérialisable pour l'état de la grille
├── GridResolution.java    # Contient la paire grille initiale + solution
```

---

## Technologies Utilisées

- **Java 23** (source & cible)
- **Maven** (outil de build)
- **Java Swing** (interface graphique)
- **Sérialisation Java** (sauvegarde/chargement)

---

## Compilation et Exécution

### Prérequis

- Java Development Kit (JDK) 23 ou ultérieur
- Apache Maven 3.x

### Compilation

```bash
mvn clean compile
```

### Exécution (Mode Console)

```bash
mvn exec:java -Dexec.mainClass="com.lsiproject.app.Main"
```

Ou directement :

```bash
java -cp target/classes com.lsiproject.app.Main
```

### Exécution (Mode GUI)

```bash
java -cp target/classes com.lsiproject.app.BinairoGUI
```

---

## Utilisation

### Mode Console

1. Lancez l'application.
2. Choisissez **Résolution Manuelle** (jouer vous-même) ou **Résolution IA** (résolution automatique).
3. Entrez une **taille de grille paire** (≥ 4).
4. Créez la grille :
   - **Manuelle** – Entrez les indices au format `ligne colonne valeur` (indexé à partir de 1). Tapez `FIN` pour terminer.
   - **Aléatoire** – Génère automatiquement un puzzle.
5. Le solveur valide la résolubilité avant de procéder.
6. En mode manuel, utilisez `M` pour un mouvement, `A` pour l'aide, `S` pour sauvegarder, `Q` pour quitter.

### Mode GUI

1. Lancez `BinairoGUI`.
2. Sélectionnez le **mode de jeu** (Manuel ou IA).
3. Choisissez la **taille de la grille** (4, 6, 8, 10 ou 12).
4. Configurez les **heuristiques** (MVR, Degré, LCV, AC-3, AC-4, FC).
5. Cliquez sur **"Créer/Charger Grille"** pour créer une grille (manuelle, aléatoire ou exemple).
6. Cliquez sur **"Démarrer la Résolution"** pour valider et commencer.
7. En mode manuel, cliquez sur les cases vides pour les remplir avec 0 ou 1.
8. Utilisez **"Aide/Suggestion"** pour obtenir des indices.
9. Sauvegardez/chargez les parties via le panneau dédié.

---

## Détails du Solveur CSP

Le solveur utilise une **recherche par backtracking** avec des améliorations optionnelles :

### Sélection de Variable
- **MRV (Minimum Remaining Values) :** Sélectionne la cellule avec le plus petit domaine (le moins de valeurs possibles). Cela réduit le facteur de branchement dès le début.
- **Heuristique de Degré :** Départage les égalités en sélectionnant la cellule avec le plus de voisins non assignés (ligne + colonne).

### Ordre des Valeurs
- **LCV (Least Constraining Value) :** Ordonne les valeurs (0, 1) selon le nombre d'options qu'elles éliminent chez les cellules voisines. La valeur qui laisse le plus de flexibilité est essayée en premier.

### Propagation de Contraintes
- **AC-3 (Arc Consistency 3) :** Étape de prétraitement qui supprime itérativement des domaines les valeurs qui violent les contraintes (R1, R2) avec un voisin. S'exécute jusqu'à atteindre un point fixe.
- **AC-4 (Arc Consistency 4) :** Variante d'AC-3 avec la même logique (structures de données conceptuellement optimisées, mais implémentée à l'identique pour la stabilité).
- **Forward Checking (FC) :** Après chaque assignation, supprime les valeurs incohérentes des domaines des cellules non assignées dans la même ligne/colonne. Détecte les échecs précoces.

### Algorithme de Recherche
```
cspBacktracking(grille):
  1. Si la grille est complète et valide → retourner la grille (solution trouvée)
  2. Sélectionner une variable non assignée (MRV + Degré)
  3. Pour chaque valeur dans le domaine ordonné (LCV) :
     a. Assigner la valeur
     b. Appliquer le Forward Checking
     c. Si cohérent → récursion
     d. Si succès → retourner la solution
  4. Retourner null (backtrack)
```

---

## Métriques de Performance

Le solveur enregistre :
- **Temps de résolution** (en millisecondes)
- **Nœuds explorés** (nombre d'appels récursifs)

Ces métriques sont affichées après la résolution IA, permettant de comparer différentes configurations d'heuristiques.

---

## Licence

Ce projet a été développé dans le cadre d'un travail académique (Projet LSI).

