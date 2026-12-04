# Tableau de bord Power BI : suivi des projets Sanitoral

Projet OpenClassrooms (Data Analyst) : suivi de l'avancement de 104 projets IT et Marketing, avec alertes à partir de 15 % d'écart (coût, délai, livrables).

## Contexte
Mission réalisée pour ESN Data, pour le client Sanitoral. Trois profils d'utilisateurs : directeur général, directeur régional et directeur pays.

## Product Strategy Canvas
Avant de construire le tableau de bord, j'ai formalisé les besoins des utilisateurs dans un Product Strategy Canvas : 3 profils, 9 user stories.

![Product Strategy Canvas](docs/Product_Strategy_Canvas_marine.png)

| Profil | Besoin principal |
|---|---|
| Directeur général | Vision globale du portefeuille, axes d'amélioration, alerte à 15 % d'écart |
| Directeur régional | Suivi des projets de sa région, alertes, filtres par pays, type de projet et dates |
| Directeur pays | Indicateurs clés (coûts, délais, livrables), projets en écart, suivi phase par phase |

## Aperçu
![Vue globale](screenshots/01_vue_globale.png)
![Analyse](screenshots/02_analyse.png)
![Détail par projet](screenshots/03_detail_projet.png)
![Synthèse](screenshots/04_synthese.png)

## Ce que contient le projet
- Product Strategy Canvas (`docs/`)
- Préparation des données dans Power Query
- Modèle en étoile : clé ID_Phase, relations 1-1 et 1-plusieurs
- Mesures DAX : écarts de coût, de délai et de livrables, et alertes
- Sécurité par rôle (RLS) : directeur général, région, pays
- Recommandation stratégique

## Préparation des données
![Préparation des données](screenshots/05_preparation_donnees.png)

## Modèle de données
![Modèle de données](screenshots/06_modele_donnees.png)

## Compétences
Power BI, Power Query, DAX, modélisation de données, row-level security, data storytelling, Product Strategy Canvas.

## Utilisation
Ouvrir le fichier `.pbix` avec Power BI Desktop. Pour actualiser : remplacer l'Excel de `data/` (mêmes noms d'onglets et de colonnes), puis Accueil → Actualiser. Si le chemin du fichier change : Transformer les données → Paramètres de la source de données → Modifier la source.

## Auteur
Ahmed Zid
