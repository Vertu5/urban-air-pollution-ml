# 🌍 Pollution de l'Air Urbain (Machine Learning)

*Lire ce document dans d'autres langues : [English 🇬🇧](README.md)*

[![Language: R](https://img.shields.io/badge/Language-R-blue.svg)](https://www.r-project.org/)
[![Topic: Machine Learning](https://img.shields.io/badge/Topic-Machine%20Learning-orange.svg)]()
[![Domain: Spatio--Temporal](https://img.shields.io/badge/Domain-Spatio--Temporal-green.svg)]()

Un **Pipeline de Machine Learning Spatio-Temporel** complet, développé pour prédire la concentration de particules nocives PM2.5 dans plusieurs villes africaines.

---

## 📌 Formulation du Problème et Objectifs

La pollution de l'air est un problème de santé publique majeur au niveau mondial. L'Organisation mondiale de la santé (OMS) estime que 4,2 millions de personnes meurent chaque année suite à l'exposition à la pollution de l'air extérieur. Les particules les plus dangereuses sont les PM2.5 (diamètre < 2,5 micromètres), capables de pénétrer profondément dans les poumons et la circulation sanguine.

**Le défi principal :** Prédire les concentrations de PM2.5 pour différentes villes africaines en combinant des données de capteurs au sol (souvent incomplètes), des données météorologiques, et des images satellites.

---

## 🗺️ Compréhension des Données

Les données des capteurs en conditions réelles sont notoirement bruitées et incomplètes. Notre jeu de données comprend :
1. **Capteurs au sol :** Niveaux historiques de pollution avec de graves lacunes (données manquantes).
2. **Données Météorologiques :** Vitesse du vent, température, humidité.
3. **Données Satellites :** Relevés géographiques et atmosphériques à large échelle.

---

## 🚀 Améliorations Clés & Architecture

### 1. Imputation et Nettoyage des Données
En raison de l'extrême rareté des données temporelles, des stratégies d'imputation statistique avancées ont été mises en œuvre pour reconstruire intelligemment les valeurs manquantes avant même de commencer la modélisation.

### 2. Alignement Spatio-Temporel
Fusion des relevés localisés des capteurs au sol avec les vastes données météorologiques satellitaires grâce à une ingénierie des caractéristiques (feature engineering) sophistiquée.

### 3. Modèles d'Apprentissage Statistique
Entraînement et comparaison de modèles de régression non linéaires (comme Random Forests et Gradient Boosting) sous R pour prévoir efficacement les niveaux de PM2.5.

---

## 📊 Visualisations & Analyse des Résultats

### 1. Exploration des Données & Statistiques
![Exploration des données](fig1.png)
*Exploration initiale des données mettant en évidence les distributions statistiques et le défi posé par les valeurs manquantes à travers les villes.*

### 2. Tendances Géospatiales
![Analyse Géospatiale](fig2.png)
*Analyse de la variable cible et de sa relation avec les covariables météorologiques.*

### 3. Performance Prédictive
![Évaluation des Résultats](fig3.png)
*Évaluation finale du modèle, illustrant la performance prédictive et l'importance des caractéristiques (feature importance).*

---

## 📂 Structure du Répertoire

```
urban-air-pollution-ml/
│
├── README.md                           # Documentation du projet (Anglais)
├── README.fr.md                        # Documentation du projet (Français)
├── PML_Project_Notebook.ipynb          # Notebook R principal contenant le pipeline
│
├── Train.csv                           # Jeu de données d'entraînement
├── Test.csv                            # Jeu de données de test
├── final_imputing.csv                  # Données intermédiaires nettoyées
│
└── fig1.png, fig2.png, fig3.png        # Exports des visualisations
```

---

## ⚡ Démarrage Rapide

### 1. Prérequis
Vous aurez besoin d'un **environnement R** fonctionnel (ou de Jupyter Notebook avec un noyau R installé) pour exécuter le code.

### 2. Exécution
Ouvrez `PML_Project_Notebook.ipynb` dans Jupyter Notebook, JupyterLab ou VS Code (avec les extensions R) et exécutez les cellules de manière séquentielle pour reproduire l'imputation des données et l'entraînement du modèle.

---

## 👨‍💻 Auteur
**NDINGA OBA Olivier Vertu**
