# Superstore Analytics Dashboard

## Contexte du projet

Ce projet vise à analyser les **données de ventes d’un superstore** à l’aide d’un **dashboard interactif Power BI**, afin de mieux comprendre la performance commerciale, la rentabilité, ainsi que les comportements d’achat des clients.

Il s’inscrit dans une démarche complète de **Business Intelligence**, depuis l’exploration et la préparation des données jusqu’à la création de visualisations interactives permettant une excellente **aide à la décision**.

---

## Outils & Technologies

* **Power BI** : power query, data modeling, DAX, visualisations interactives
* **Dataset Superstore** : ventes, clients, produits, régions

---


## Aperçu du Dashboard

### Data Modelisation
![Vue globale](images/data_model.png)

Elle est composée de la table des faits qui est en relation avec la table de date, de personne et de produits retournés.

### Vue globale – Performance commerciale

![Vue globale](images/home_1.png)



![Vue globale avec filtre sous forme de pop up](images/home_2.png)

Cette page fournit une vue d’ensemble des indicateurs clés :

* **Total Sales** : les ventes
* **Total Profit** : le profit 
* **Number of Orders** : le nombre de commandes

Les visualisations sont dynamiques grâce à un sélecteur de mesure, permettant d'aller d'une mesure à l'autre pour l'analyse.

#### Analyse temporelle des ventes

* Évolution des profits dans le temps (selon une année en faisant une somme cumulée sur une année). On Compare également cette évolution à celle de l'année dernière.
La visualisation est telle qu'elle permet de switcher entre tendance temporelle comparative entre l'année courante et la précédente et le cumulé du profit sur l'année courante.

#### Analyse par catégorie et sous-catégorie de produit

* Performance par **Category** et **Sub-Category**
* Identification des produits les plus et moins rentables

#### Analyse géographique

* Performance par **Region**, **State** ou **City**
* Comparaison des zones géographiques pour voir les zones les plus ou moins rentables 

#### Analyse clients & segments

* Analyse par Customer Segment qui represente le type de client (Consumer, Corporate, Home Office). 
Consumer regroupe les clients particuliers, tandis que Home Office et Corporate concernent des usages professionnels à des échelles différentes.



