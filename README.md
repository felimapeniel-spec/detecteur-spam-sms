# Détecteur de SMS indésirables (Spam) – Français

## 1. Présentation du projet

Ce projet consiste à développer un système intelligent capable de détecter automatiquement les SMS indésirables (Spam) et de les distinguer des messages normaux (Ham).

Il repose sur des techniques de traitement automatique du langage naturel (NLP) et de Machine Learning afin d'analyser le contenu textuel des messages et de déterminer leur catégorie.

L'objectif est de construire un modèle de classification automatique adapté aux SMS en français.

## 2. Objectifs

Les principaux objectifs du projet sont :

- Analyser et explorer un jeu de données contenant des SMS en français.
- Prétraiter les données et supprimer les messages dupliqués.
- Transformer les textes en représentations numériques exploitables par un algorithme.
- Entraîner un modèle de Machine Learning pour classifier les SMS.
- Évaluer les performances du modèle.
- Analyser les erreurs de classification afin de comprendre les difficultés rencontrées.

## 3. Technologies et bibliothèques utilisées

Le projet est développé en Python avec les bibliothèques suivantes :

| Technologie | Utilisation |
|---|---|
| Python | Langage de programmation |
| Pandas | Manipulation et exploration des données |
| Scikit-learn | Entraînement et évaluation du modèle |
| TF-IDF | Transformation des textes en vecteurs numériques |
| Logistic Regression | Classification des SMS |
| Matplotlib | Visualisation de la matrice de confusion |
| Jupyter Notebook | Environnement de développement |

## 4. Jeu de données

Le projet utilise une version française du jeu de données **SMS Spam Collection**, traduite à partir de données initialement en anglais.

Source : Djochrist – Kaggle SMS Spam Collection Dataset French.

Les données sont récupérées directement depuis un dépôt GitHub.

Chaque message appartient à l'une des deux catégories suivantes :

- **Ham** : message normal et légitime.
- **Spam** : message indésirable ou potentiellement frauduleux.

Une étape de nettoyage permet de supprimer les valeurs manquantes et les messages dupliqués.

## 5. Méthodologie

Le développement du système suit cinq étapes principales.

### Étape 1 : Chargement et exploration des données

- Importation du jeu de données avec Pandas.
- Identification des différentes catégories.
- Comptage des messages normaux et indésirables.
- Suppression des valeurs manquantes et des doublons.

### Étape 2 : Séparation des données

Les données sont divisées en deux ensembles :

- 80 % pour l'entraînement.
- 20 % pour le test.

La séparation est stratifiée afin de conserver les proportions des catégories dans les deux ensembles.

### Étape 3 : Entraînement du modèle

Le système utilise une combinaison de deux techniques :

**TF-IDF (Term Frequency – Inverse Document Frequency)**

Cette méthode transforme les messages textuels en représentations numériques en tenant compte de l'importance des mots dans les documents.

**Régression logistique (Logistic Regression)**

Cet algorithme de Machine Learning apprend à distinguer les messages normaux des messages indésirables à partir des représentations numériques produites par TF-IDF.

Le paramètre `class_weight="balanced"` permet de prendre en compte un éventuel déséquilibre entre les catégories.

### Étape 4 : Évaluation du modèle

Les performances sont évaluées à l'aide de plusieurs indicateurs :

- **Accuracy (précision globale)** : proportion de prédictions correctes.
- **Precision** : proportion des SMS prédits comme spam qui sont réellement des spams.
- **Recall** : proportion des SMS indésirables correctement détectés.
- **F1-score** : équilibre entre la précision et le rappel.

Une matrice de confusion permet également de visualiser les classifications correctes et les erreurs.

### Étape 5 : Analyse des erreurs

Cette dernière étape consiste à examiner les messages mal classés par le modèle.

L'analyse cherche notamment à identifier :

- Les messages présentant un caractère urgent.
- Les messages utilisant une fausse autorité.
- Les messages faisant miroiter un gain financier.
- Les messages ambigus pouvant être confondus avec des communications légitimes.

Cette analyse permet de mieux comprendre les limites du modèle et les difficultés de classification.

## 6. Installation et exécution

### Prérequis

- Python 3
- Jupyter Notebook ou JupyterLab
- Une connexion Internet pour télécharger les données.

### Installation des dépendances

Exécuter la commande suivante dans un terminal :

```bash
pip install pandas scikit-learn matplotlib jupyter
```

### Lancement du projet

1. Télécharger ou cloner le dépôt contenant le projet.
2. Ouvrir le fichier `detecteur_sms_fr.ipynb` dans Jupyter Notebook ou JupyterLab.
3. Exécuter les cellules dans l'ordre, de la première à la dernière.
4. Consulter les résultats d'entraînement, les indicateurs d'évaluation et les erreurs de classification.

## 7. Limites du projet

Malgré son intérêt, ce système présente certaines limites :

- Les données utilisées sont relativement anciennes.
- Le jeu de données est issu d'une traduction de messages initialement en anglais.
- Le modèle peut rencontrer des difficultés avec les formulations ambiguës.
- Les SMS analysés ne représentent pas nécessairement toutes les formes actuelles de fraude et de spam.
- Le système ne garantit pas la détection de tous les messages frauduleux.

## 8. Perspectives d'amélioration

Plusieurs améliorations peuvent être envisagées :

- Utiliser un jeu de données français plus récent et plus représentatif.
- Ajouter une étape de prétraitement linguistique.
- Comparer plusieurs algorithmes de classification.
- Tester des modèles plus avancés de traitement automatique du langage naturel.
- Développer une interface permettant de saisir directement un SMS et d'obtenir sa classification.

## 9. Conclusion

Ce projet constitue une application pratique du Machine Learning et du traitement automatique du langage naturel.

Il permet de mettre en œuvre les différentes étapes d'un projet de classification textuelle : exploration des données, préparation, entraînement, évaluation et analyse des erreurs.

Il représente également une première approche de la détection automatisée des messages indésirables en langue française.

---

**Projet :** Détecteur de SMS indésirables – Français  
**Langage :** Python  
**Domaine :** Intelligence artificielle / Machine Learning / NLP  
**Environnement :** Jupyter Notebook
