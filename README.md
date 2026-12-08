# MarocTech | Sales & HR Analytics Dashboard

**Projet personnel de Business Intelligence réalisé avec Power BI**

## 1. Présentation du projet

Ce projet consiste à concevoir un tableau de bord interactif avec Power BI afin d'analyser les performances commerciales et les indicateurs des ressources humaines d'une entreprise fictive appelée **MarocTech**.

L'objectif est de transformer des données brutes en informations exploitables pour faciliter le suivi de l'activité commerciale, l'analyse des ventes et le pilotage des ressources humaines.

Ce projet couvre les principales étapes d'un processus d'analyse décisionnelle : préparation des données, modélisation, création de mesures DAX et conception de tableaux de bord interactifs.

## 2. Contexte métier et problématique

MarocTech est une entreprise fictive utilisée comme contexte métier pour ce projet.

L'entreprise souhaite disposer d'une vision globale de son activité afin de répondre à plusieurs questions :

- Quel est le niveau des ventes réalisées ?
- Comment évoluent les ventes au fil du temps ?
- Quels sont les produits, clients et villes qui contribuent le plus aux ventes ?
- Quelle est la répartition des commandes selon leur statut ?
- Quel est l'effectif de l'entreprise ?
- Comment suivre les départs et les performances des vendeurs ?

Le tableau de bord a été conçu pour répondre à ces questions à travers des indicateurs clés et des visualisations interactives.

## 3. Objectifs du projet

Les principaux objectifs sont :

- Préparer et nettoyer les données avec Power Query.
- Vérifier la qualité et la cohérence des données.
- Construire un modèle de données relationnel.
- Créer des indicateurs de performance avec DAX.
- Analyser les ventes selon plusieurs dimensions.
- Suivre les principaux indicateurs des ressources humaines.
- Concevoir un rapport interactif et facile à utiliser.
- Mettre en place une sécurité au niveau des lignes (RLS).

## 4. Sources et structure des données

Le projet repose sur cinq fichiers CSV contenant les données utilisées dans l'analyse.

| Fichier | Description |
|---|---|
| `clients.csv` | Informations sur les clients et leurs villes |
| `departements.csv` | Informations sur les départements |
| `produits.csv` | Informations sur les produits et leurs prix |
| `ventes.csv` | Informations sur les ventes et les commandes |
| `employes.csv` | Informations sur les employés et les vendeurs |

Une table calendrier `DimDate` a également été créée directement dans Power BI afin de faciliter l'analyse temporelle.

## 5. Préparation et qualité des données

La préparation des données a été réalisée avec **Power Query**.

Les principales opérations effectuées sont :

- Vérification des types de données.
- Suppression des doublons exacts dans la table des ventes.
- Harmonisation des valeurs textuelles, notamment les noms des villes.
- Vérification des valeurs manquantes.
- Contrôle des valeurs numériques et des quantités négatives.
- Préparation des tables pour la modélisation.

### Quelques contrôles réalisés sur les ventes

- Nombre initial de lignes : 3 015.
- Nombre de lignes après suppression des doublons exacts : 3 000.
- Nombre de commandes payées : 1 855.
- Nombre de commandes en attente : 569.
- Nombre de commandes annulées : 576.
- 50 valeurs manquantes dans `EmployeID` ont été conservées, sans création d'identifiants artificiels.
- Les quantités négatives ont été conservées pour ne pas modifier les données sans validation de leur signification métier.

## 6. Modélisation des données

Le modèle de données a été construit dans Power BI à partir des tables suivantes :

- `Ventes`
- `Produits`
- `Clients`
- `Employes`
- `Departements`
- `DimDate`

Les relations entre les tables permettent d'analyser les ventes selon les clients, les produits, les employés, les départements et les périodes.

La table `DimDate` a été créée dans Power BI avec les informations suivantes :

- Année
- Numéro du mois
- Nom du mois en français
- Trimestre

Une relation active de type un-à-plusieurs a été mise en place entre `DimDate[Date]` et `Ventes[DateVente]`.

## 7. Développement des mesures DAX

Des mesures DAX ont été créées pour calculer les indicateurs nécessaires à l'analyse commerciale et RH.

### Mesures de ventes et de commandes

- `Ventes Payées`
- `Ventes N-1`
- `Ventes YTD`
- `Croissance %`
- `Panier Moyen Payé`
- `Commandes Payées`
- `Nb Commandes Total`
- `Nb Commandes Annulées`
- `Taux d'Annulation`
- `Ventes Rabat`
- `Moyenne_quantite`
- `% du Total`
- `Clients Actifs`
- `NB Clients`
- `Meilleur Vendeur`

### Mesures des ressources humaines

- `Effectif`
- `Nb Depart`
- `Taux Turnover`
- `Ecart`

Ces mesures permettent de suivre les indicateurs clés et d'analyser les résultats selon les filtres et les dimensions du rapport.

## 8. Conception du tableau de bord

Le rapport Power BI est organisé en trois pages complémentaires.

### 8.1 Vue d'ensemble des ventes

Cette page présente une vision globale des performances commerciales à travers les indicateurs clés :

- Ventes payées
- Commandes payées
- Panier moyen payé
- Clients actifs

Elle comprend également l'évolution mensuelle des ventes, les ventes par catégorie de produits, le Top 5 des clients et la répartition des commandes par statut.

![Vue d'ensemble des ventes](Vue.PNG)

### 8.2 Analyse détaillée des ventes

Cette page permet d'approfondir l'analyse commerciale selon plusieurs dimensions :

- Ventes par ville.
- Top 5 des produits.
- Ventes par segment de clientèle.
- Analyse croisée des ventes par ville et catégorie de produits.

![Analyse détaillée des ventes](Analyse.PNG)

### 8.3 Ressources humaines et vendeurs

Cette page est consacrée au suivi des ressources humaines et à l'analyse des performances des vendeurs.

Elle présente notamment :

- L'effectif total.
- Le nombre de départs.
- Le taux de turnover.
- La répartition des employés par département.
- Les ventes par vendeur.

![Ressources humaines et vendeurs](RHP.PNG)

## 9. Interactivité et filtres

Des segments (slicers) ont été intégrés afin de permettre une exploration dynamique des données.

Les filtres disponibles comprennent notamment :

- Année
- Ville
- Département

Les visualisations et les indicateurs s'adaptent aux sélections effectuées par l'utilisateur.

## 10. Sécurité des données – Row-Level Security (RLS)

Une règle de sécurité au niveau des lignes (RLS) a été créée dans Power BI Desktop.

Un rôle nommé `Rabat` a été configuré avec la condition suivante :

`[Ville] = "Rabat"`

La règle a été testée dans Power BI Desktop à l'aide de la fonctionnalité **View as**.

L'affectation des utilisateurs et les tests de sécurité dans Power BI Service restent à finaliser.

## 11. Technologies et outils utilisés

| Outil / Technologie | Utilisation |
|---|---|
| Power BI Desktop | Modélisation et création des tableaux de bord |
| Power Query | Préparation et nettoyage des données |
| DAX | Création des mesures et indicateurs |
| CSV | Sources de données |
| Power BI Service | Publication du rapport |
| GitHub | Versionnement et présentation du projet |

## 12. Structure du dépôt GitHub

Les fichiers du projet sont organisés directement à la racine du dépôt.

```text
MarocTech-Sales-HR-Analytics/
│
├── clients.csv
├── departements.csv
├── produits.csv
├── ventes.csv
├── employes.csv
│
├── MarocTech.pbix
│
├── Vue.PNG
├── Analyse.PNG
├── RHP.PNG
│
└── README.md
```

## 13. Compétences mobilisées

La réalisation de ce projet a permis de mobiliser les compétences suivantes :

**Business Intelligence et Data Analytics**
- Analyse des données commerciales et RH.
- Création de KPI et suivi des performances.
- Data Visualization.
- Analyse multidimensionnelle.

**Préparation et modélisation des données**
- Nettoyage et transformation avec Power Query.
- Contrôle de la qualité des données.
- Modélisation relationnelle.
- Création d'une table calendrier.

**Analyse avec DAX**
- Création de mesures.
- Calculs de périodes et comparaisons temporelles.
- Analyse des ventes et des indicateurs RH.
- Utilisation de filtres et de contextes d'analyse.

**Autres compétences**
- Publication d'un rapport Power BI.
- Mise en place de RLS.
- Organisation d'un projet sur GitHub.

## 14. Conclusion

Ce projet représente une mise en pratique des compétences en Data Analytics et Business Intelligence.

Il m'a permis de travailler sur différentes étapes d'un projet décisionnel, depuis la préparation des données jusqu'à la création d'un tableau de bord interactif, en passant par la modélisation et le développement de mesures DAX.

Il constitue une réalisation personnelle dans le cadre de mon apprentissage et de mon développement de compétences en analyse de données et Business Intelligence.

---

**Projet réalisé à des fins d'apprentissage et de portfolio. MarocTech est une entreprise fictive.**
