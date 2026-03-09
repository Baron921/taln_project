# DEFT2013 Tâche 2 : [Nom de ton équipe - Optionnel]
[Ton NOM] [Ton Prenom] - [NOM Binôme] [Prenom Binôme]

## Description de la tâche
L'objectif de cette tâche est d'attribuer automatiquement la catégorie correcte (**Entrée**, **Plat principal** ou **Dessert**) à des recettes de cuisine en se basant sur leur contenu textuel (titre et instructions). 

**Exemples de documents :**
- **Document [ID_1]** : *Titre : "Blancs de poulet aux pépites de chocolat amer et amandes grillées"* | Instructions : "Dans une poêle..." -> **Plat principal** (Exemple illustrant l'ambiguïté lexicale du mot "chocolat").
- **Document [ID_2]** : *Titre : "Chocolat chaud crémeux à la pralinoise"* | Instructions : "Mélanger..." -> **Entrée** (Boisson classée ici en entrée).

## Statistiques corpus
- **Nombre de documents d'entraînement (Train) :** [Taille de data_train, ex: 9980]
- **Nombre de documents de développement (Dev/Val) :** 2495 documents.
- **Nombre de documents de test :** [Taille de data_test]

**Répartition des étiquettes (estimée sur le sous-ensemble de développement) :**
- Plat principal : ~46,5% (1161 documents)
- Dessert : ~30,1% (752 documents)
- Entrée : ~23,3% (582 documents)
*Note : Le corpus présente un déséquilibre notable en faveur de la classe "Plat principal".*

## Méthodes proposées

### Run1: baseline (méthode de référence)
**Description de la méthode:** Baseline triviale consistant à toujours prédire la classe majoritairement présente dans le corpus d'apprentissage (Plat principal).
- **Descripteurs utilisés:** Aucun (approche statistique naïve).
- **Classifieur utilisé:** `DummyClassifier` (strategy='most_frequent') de Scikit-learn.

### Run2: Méthode A (Sac de mots + Naive Bayes)
**Description de la méthode:** Modèle probabiliste de référence en classification de textes, s'appuyant sur l'hypothèse d'indépendance des mots.
- **Descripteurs utilisés:** Sac de mots (comptage d'occurrences absolues), unigrammes uniquement, filtrage des mots vides français.
- **Classifieur utilisé:** `MultinomialNB` (Naive Bayes Multinomial).

### Run3: Méthode B (Modèle Linéaire + TF-IDF)
**Description de la méthode:** Modèle cherchant à pénaliser le vocabulaire culinaire transversal (ex: *eau, cuire, minutes*) pour valoriser les mots rares et discriminants, tout en prenant en compte les expressions composées.
- **Descripteurs utilisés:** TF-IDF (Term Frequency-Inverse Document Frequency), unigrammes et bigrammes (ngram_range=(1,2)), min_df=3, max_df=0.5.
- **Classifieur utilisé:** `LogisticRegression` avec gestion du déséquilibre des classes (`class_weight='balanced'`).

### Run4: Méthode C (Modèle Enrichi) (pour aller plus loin)
**Description de la méthode:** Modèle hybride combinant la matrice vectorielle du texte avec des traits linguistiques spécifiques extraits heuristiquement pour tenter de lever l'ambiguïté entre les Entrées et les Plats.
- **Descripteurs utilisés:** Concaténation de la matrice TF-IDF (identique au Run3) avec des descripteurs numériques mis à l'échelle (`StandardScaler`) : 
  - Longueur de la recette (nombre de mots).
  - Comptage d'occurrences de termes "sucrés" (sucre, chocolat, miel...).
  - Comptage d'occurrences de termes "salés" (sel, poivre, viande...).
- **Classifieur utilisé:** `LogisticRegression` (identique au Run3).

## Résultats

| Run | f1 Score (Macro) |
| -------- | --------:|
| baseline | [Score Baseline, ex: 18,5] |
| METH 2 (Naive Bayes) | [Score Méthode A, ex: 79,2] |
| METH 3 (RegLog + TF-IDF) | 85,6 |
| METH 4 (Modèle Enrichi) | 84,5 |

---

# Classification de Recettes de Cuisine - Projet d'Introduction au TALN

## 🎯 Objectif du Projet
Ce projet vise à concevoir et évaluer des modèles d'apprentissage automatique capables de classifier automatiquement des recettes de cuisine en trois catégories : **Entrée**, **Plat principal**, et **Dessert**, en se basant sur leurs données textuelles (titres et instructions).

## 📊 1. Exploration des Données
L'analyse qualitative et quantitative du corpus d'entraînement a révélé plusieurs défis inhérents à la tâche :
* **Déséquilibre des classes :** La répartition des catégories n'est pas uniforme (forte présence des Plats principaux), ce qui justifie l'utilisation de la métrique **Macro-F1** pour évaluer correctement nos modèles.
* **Spécificités lexicales :** L'extraction du vocabulaire via TF-IDF montre que la classe "Dessert" possède un champ lexical très exclusif (*sucre, chocolat, beurre*).
* **Ambiguïté :** Les instructions des "Entrées" et des "Plats principaux" partagent un vocabulaire procédural lourd (*cuire, huile, poêle, minutes*) et certains ingrédients (*crevettes, marrons*). Les titres seuls sont trop courts pour être suffisants, rendant l'utilisation du texte complet indispensable malgré le bruit.

## ⚙️ 2. Mise en place des Baselines
Pour établir un point de comparaison rigoureux, deux modèles de référence ont été évalués :
* **Baseline 1 (Prédiction aléatoire uniforme) :** Macro-F1 ≈ 0.33
* **Baseline 2 (Classe majoritaire - Plat principal) :** Macro-F1 extrêmement bas, le modèle ayant 0% de réussite sur les Entrées et les Desserts.

## 🧠 3. Méthodologie et Modélisation
Quatre approches progressives ont été implémentées à l'aide de *Pipelines* Scikit-Learn pour éviter toute fuite de données :

* **Méthode A (Sac de mots + Naive Bayes) :** Modèle de base utilisant un comptage d'unigrammes classiques.
* **Méthode B (TF-IDF + Régression Logistique) :** Modèle linéaire exploitant des unigrammes et bigrammes (1-2), avec pondération des classes (`class_weight='balanced'`). **C'est notre modèle le plus performant.**
* **Méthode C (Modèle Enrichi) :** Ajout de traits linguistiques heuristiques (longueur du texte, comptage de termes sucrés/salés) concaténés à la matrice TF-IDF.
* **Méthode D (Réseau de Neurones - MLP) :** Approche non-linéaire (Deep Learning) exploratoire.

## 🏆 4. Résultats Quantitatifs
La **Méthode B** s'est avérée être la plus robuste, surpassant les approches enrichies et neuronales.

| Modèle | Accuracy | Macro-F1 |
| :--- | :---: | :---: |
| Méthode B (Régression Logistique) | **0.8641** | **0.8556** |
| Méthode C (Modèle Enrichi) | 0.8529 | 0.8447 |
| Méthode D (MLP - Deep Learning) | 0.8549 | 0.8367 |

*Note : La baisse de performance de la Méthode C s'explique par la redondance de l'information (le TF-IDF capturait déjà l'importance des mots "sucrés/salés"). La baisse de la Méthode D illustre la difficulté des réseaux de neurones face à la haute dimensionnalité d'un petit corpus textuel (surapprentissage).*

## 🔍 5. Interprétabilité et Analyse Qualitative
L'analyse des coefficients de la Régression Logistique (Méthode B) confirme la cohérence sémantique du modèle :
* **Desserts :** Fortement portés par le mot *sucre* (poids > 9.8) et *chocolat*.
* **Plats principaux :** Identifiés par la combinaison de viandes (*viande, poulet*) et de méthodes de cuisson (*poêle, rôti*).
* **Entrées :** Vocabulaire moins discriminant (*salade, vinaigre, frais*), ce qui explique la confusion résiduelle avec les plats principaux (F1-score plus bas sur cette classe).

**Analyse des erreurs :** L'extraction des mauvaises prédictions montre que le modèle trébuche principalement sur la polysémie (ex: "pommes" confondues avec "pommes de terre") et la présence d'ingrédients traditionnellement associés à d'autres plats (ex: crevettes poêlées).

## 💻 6. Exécution du code
Les bibliothèques suivantes sont requises pour exécuter le Notebook `.ipynb` :
* `pandas`, `numpy`
* `scikit-learn`, `scipy`
* `nltk` (avec téléchargement des *stopwords* français)
* `matplotlib`, `seaborn`