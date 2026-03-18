# PROJET TRAITEMENT AUTOMATIQUE DE LA LANGUE : Classification automatique de recettes de cuisine

---

Ce projet a été réalisé dans le cadre du **Master 1 ATAL (Apprentissage et Traitement Automatique de la Langue)** à **Nantes Université**. 

L'objectif de cette étude est de concevoir, d'entraîner et d'évaluer plusieurs modèles de Machine Learning capables de classer automatiquement le texte d'une recette de cuisine française dans l'une de ces trois catégories : **Entrée**, **Plat principal** ou **Dessert**.

---

## Installation et Préparation

Suivez scrupuleusement ces étapes pour configurer le projet sur votre machine.

### 1. Clonage du projet
```bash
git clone <url-du-depot>
cd base-de-donnees-avancees
```
### 2. Installation des dépendances
Si vous utilisez un environnement virtuel :
```bash
# création de l'environnement
python -m venv .venv
```
```bash
# activation (Linux/macOS)
source .venv/bin/activate
```
```bash
# activation (Windows)
.venv\Scripts\activate
```
```bash
# installe toutes les bibliothèques nécessaires
pip install -r requirements.txt
```