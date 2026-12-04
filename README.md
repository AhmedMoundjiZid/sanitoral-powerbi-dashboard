<h1 align="center">📊 Tableau de bord Power BI : suivi des projets Sanitoral</h1>

<p align="center">
  Projet Data Analyst · Power BI · Power Query · DAX · Row-Level Security
</p>

<p align="center">
  <img src="screenshots/01_vue_globale.png" alt="Vue globale du tableau de bord" width="85%">
</p>

---

## 📑 Sommaire
1. [Contexte](#-contexte)
2. [Résultats clés](#-résultats-clés)
3. [Product Strategy Canvas](#-product-strategy-canvas)
4. [Le tableau de bord](#-le-tableau-de-bord)
5. [Préparation des données](#-préparation-des-données)
6. [Modèle de données](#-modèle-de-données)
7. [Compétences](#-compétences)
8. [Utilisation](#-utilisation)

---

## 🎯 Contexte
Mission réalisée en tant que Data Analyst pour **ESN Data**, pour le client **Sanitoral** : suivre l'avancement de **104 projets IT et Marketing**, avec des alertes dès **15 % d'écart** sur le coût, les délais ou les livrables.

Trois profils d'utilisateurs, chacun avec sa vue : **directeur général**, **directeur régional** et **directeur pays**.

## 📈 Résultats clés
| Indicateur | Valeur |
|---|---|
| Projets suivis | **104** |
| Projets en alerte | **76 (73 %)** |
| Budget prévu / réel | 56,1 M / 60,2 M (**+7,3 %**) |
| Seuil d'alerte | 15 % |

**Recommandation :** compléter la règle d'alerte par un contrôle de l'écart de coût **total** du projet, pour distinguer les vrais dépassements budgétaires des phases mal estimées.

## 🧭 Product Strategy Canvas
Avant de construire le tableau de bord, j'ai formalisé les besoins des utilisateurs : **3 profils, 9 user stories**.

<p align="center">
  <img src="docs/Product_Strategy_Canvas_marine.png" alt="Product Strategy Canvas" width="90%">
</p>

| Profil | Besoin principal |
|---|---|
| Directeur général | Vision globale, axes d'amélioration, alerte à 15 % |
| Directeur régional | Suivi de sa région, alertes, filtres pays / type / dates |
| Directeur pays | Indicateurs clés, projets en écart, suivi phase par phase |

## 🖥️ Le tableau de bord
<table>
  <tr>
    <td align="center"><b>Analyse</b><br><img src="screenshots/02_analyse.png" width="100%"></td>
    <td align="center"><b>Détail par projet</b><br><img src="screenshots/03_detail_projet.png" width="100%"></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><b>Synthèse et recommandation</b><br><img src="screenshots/04_synthese.png" width="60%"></td>
  </tr>
</table>

**Fonctionnalités :** alertes en rouge et orange, carte colorée selon le retard par pays, segments synchronisés entre les pages, bouton Réinitialiser, et sécurité par rôle (Voir comme).

## 🧹 Préparation des données
Nettoyage dans Power Query : en-têtes, lignes vides, types, renommages, création de la clé **ID_Phase** (projet + phase).

<p align="center">
  <img src="screenshots/05_preparation_donnees.png" alt="Préparation des données" width="80%">
</p>

## 🗂️ Modèle de données
Modèle autour de la table **Projects_plans** (une ligne par phase), reliée en 1-1 aux trois tableaux de réel et en 1-plusieurs aux tables de description.

<p align="center">
  <img src="screenshots/06_modele_donnees.png" alt="Modèle de données" width="80%">
</p>

<details>
<summary><b>Détails du modèle et des rôles</b></summary>

- `ID_Phase` relie Projects_plans à Actual_Costs, Actual_Duration et Actual_Delivrable (1-1).
- `Project ID` relie Project type et Projects_Locations à Projects_plans (1-plusieurs).
- `Country` relie Country_Profiles à Projects_Locations (1-plusieurs).
- Relations automatiques sur Project ID seul supprimées (ambiguës : un projet a plusieurs phases).
- Rôles : Directeur général (aucun filtre), Directeur région (`Region = "Western Europe"`), Directeur pays (`Country = "France"`).
</details>

## 🛠️ Compétences
`Power BI` · `Power Query` · `DAX` · `Modélisation de données` · `Row-Level Security` · `Data storytelling` · `Product Strategy Canvas`

## ▶️ Utilisation
1. Ouvrir le fichier `.pbix` avec Power BI Desktop.
2. Pour actualiser : remplacer l'Excel du dossier `data/` (mêmes noms d'onglets et de colonnes), puis **Accueil → Actualiser**.
3. Si le chemin change : **Transformer les données → Paramètres de la source de données → Modifier la source**.

> Le nettoyage utilise « Choisir les colonnes » afin de rester valable si des colonnes vides sont ajoutées ou retirées dans le fichier source.

---

<p align="center">Réalisé par <b>Ahmed Zid</b></p>
