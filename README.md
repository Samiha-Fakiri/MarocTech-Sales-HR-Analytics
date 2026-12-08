# MarocTech | Sales & HR Analytics Dashboard

**Projet personnel de Business Intelligence réalisé avec Microsoft Power BI**

---

## 1. Présentation du projet

**MarocTech – Sales & HR Analytics** est un projet personnel de Business Intelligence basé sur le contexte d'une entreprise fictive.

L'objectif est de concevoir une solution de reporting interactive permettant d'analyser les performances commerciales et les indicateurs liés aux ressources humaines.

Ce projet couvre les principales étapes d'un processus de Business Intelligence : préparation des données, contrôle de leur qualité, modélisation relationnelle, développement de mesures DAX et conception de tableaux de bord interactifs.

## 2. Contexte métier et problématique

Le suivi des performances commerciales et des ressources humaines nécessite des indicateurs fiables pour faciliter l'analyse de l'activité et la prise de décision.

Ce projet vise à répondre aux questions métier suivantes :

- Quel est le montant des ventes payées et comment évolue-t-il dans le temps ?
- Quels produits et clients contribuent le plus aux ventes ?
- Quelles villes génèrent les meilleures performances commerciales ?
- Quelle est la répartition des commandes selon leur statut ?
- Combien de clients sont actifs ?
- Comment se répartissent les employés par département ?
- Quel est le nombre de départs et le taux de turnover ?
- Quels vendeurs réalisent les meilleures performances commerciales ?

## 3. Objectifs du projet

- Préparer et nettoyer les données avec Power Query.
- Identifier et contrôler les problèmes de qualité des données.
- Construire un modèle de données relationnel.
- Développer des indicateurs métier avec DAX.
- Concevoir un tableau de bord interactif.
- Analyser les performances commerciales et RH.
- Mettre en place une règle de sécurité au niveau des lignes (RLS).

## 4. Sources et structure des données

Le projet repose sur cinq fichiers CSV sources contenant les données commerciales et les informations relatives aux ressources humaines.

| Fichier source | Description |
|---|---|
| `clients.csv` | Informations sur les clients, leurs segments et leurs villes |
| `departements.csv` | Référentiel des départements |
| `produits.csv` | Informations sur les produits et leurs prix unitaires |
| `ventes.csv` | Transactions commerciales, quantités, dates et statuts des commandes |
| `employes.csv` | Informations sur les employés et leurs dates de départ |

Une sixième table, `DimDate`, a été créée directement dans Power BI afin de faciliter les analyses temporelles.

## 5. Préparation et qualité des données

La préparation des données a été réalisée avec **Power Query**.

Les principales opérations effectuées :

- Analyse de la structure et des types de données.
- Identification et suppression des doublons exacts.
- Contrôle des valeurs manquantes et des valeurs nulles.
- Standardisation des valeurs textuelles et des noms de villes.
- Vérification des identifiants et des colonnes numériques.
- Contrôle des quantités négatives.
- Conservation des différents statuts de commandes.
- Vérification des informations relatives aux employés.

### Contrôles réalisés sur la table Ventes

| Indicateur | Résultat |
|---|---:|
| Nombre initial de lignes | 3 015 |
| Doublons exacts supprimés | 15 |
| Nombre final de lignes | 3 000 |
| Commandes payées | 1 855 |
| Commandes en attente | 569 |
| Commandes annulées | 576 |
| Identifiants employés manquants | 50 |

**Points d'attention :**

- Les 50 identifiants employés manquants ont été conservés sans attribution artificielle.
- Les quantités négatives ont été conservées pour une interprétation métier complémentaire.
- Les commandes payées, en attente et annulées sont conservées afin de permettre une analyse complète des statuts.

## 6. Modélisation des données

Un modèle relationnel a été construit dans Power BI afin de structurer les différentes tables et faciliter leur exploitation.

La dimension calendrier `DimDate` a été créée dans Power BI pour permettre les analyses par année, mois et trimestre.

Elle comprend notamment les colonnes suivantes :

- Date
- Année
- Numéro du mois
- Nom du mois
- Trimestre

La relation principale relie `DimDate[Date]` à `Ventes[DateVente]` :

- Cardinalité : un-à-plusieurs (1:*)
- Relation active.
- Sens de filtrage : simple.

Le nom du mois est trié par numéro du mois afin de garantir un ordre chronologique correct dans les visualisations.

## 7. Développement des mesures DAX

Des mesures DAX ont été développées pour calculer les principaux indicateurs commerciaux et RH.

### Indicateurs commerciaux

- `Total_Ventes`
- `Ventes Payées`
- `Ventes N-1`
- `Ventes YTD`
- `Croissance %`
- `Ecart`
- `Commandes Payées`
- `Nb Commandes Annulées`
- `Nb Commandes Total`
- `Panier Moyen Payé`
- `Taux d'Annulation`
- `Moyenne_quantite`
- `% du Total`
- `Ventes Rabat`

### Indicateurs clients et vendeurs

- `Clients Actifs`
- `NB Clients`
- `Meilleur Vendeur`

### Indicateurs RH

- `Effectif`
- `Nb Depart`
- `Taux Turnover`

### Distinction entre Total_Ventes et Ventes Payées

La mesure `Total_Ventes` calcule le montant à partir des quantités et des prix unitaires :

```DAX
Total_Ventes =
SUMX(
    Ventes,
    Ventes[Quantite] * RELATED(Produits[PrixUnitaire])
)
```

Cette mesure ne contient aucun filtre sur le statut. Elle inclut donc les commandes payées, en attente et annulées.

La mesure `Ventes Payées` permet, quant à elle, d'analyser uniquement les commandes dont le statut est `Payée`.

Le montant de `Total_Ventes` ne doit pas être interprété automatiquement comme un montant encaissé.

## 8. Conception du tableau de bord

Le rapport Power BI est organisé en trois pages complémentaires.

### Page 1 – Vue d'ensemble des ventes

**Objectif :** suivre les principaux indicateurs de performance commerciale.

**KPI principaux :**
- Ventes Payées
- Commandes Payées
- Panier Moyen Payé
- Clients Actifs

**Visualisations :**
- Évolution mensuelle des ventes.
- Répartition des ventes par catégorie de produits.
- Top 5 des clients.
- Répartition des commandes par statut.

**Filtres interactifs :** Année et Ville.

### Page 2 – Analyse détaillée des ventes

**Objectif :** approfondir l'analyse des performances par produit, client et zone géographique.

**Visualisations :**
- Ventes par ville.
- Top 5 des produits.
- Ventes par segment de clients.
- Analyse croisée des ventes par ville et catégorie de produits.

**Filtres interactifs :** Année et Ville.

### Page 3 – Ressources humaines et vendeurs

**Objectif :** suivre les indicateurs RH et analyser les performances commerciales des vendeurs.

**KPI principaux :**
- Effectif
- Nombre de départs
- Taux de turnover

**Visualisations :**
- Répartition des employés par département.
- Analyse des ventes par vendeur.

**Filtre interactif :** Département.

## 9. Aperçu du tableau de bord

### Vue d'ensemble des ventes

![Vue d'ensemble des ventes](04_Screenshots/Vue.PNG)

### Analyse détaillée des ventes

![Analyse détaillée des ventes](04_Screenshots/Analyse.PNG)

### Ressources humaines et vendeurs

![Ressources humaines et vendeurs](04_Screenshots/RHP.PNG)

## 10. Sécurité des données – Row-Level Security (RLS)

Une règle de sécurité au niveau des lignes (RLS) a été créée dans Power BI Desktop.

**Nom du rôle :** `Rabat`

**Expression DAX :**

```DAX
[Ville] = "Rabat"
```

Cette règle permet de limiter les données visibles aux clients associés à la ville de Rabat lorsque le rôle est activé.

La règle a été testée dans Power BI Desktop avec la fonctionnalité **View as**.

Le rapport a été publié sur Power BI Service. L'affectation des utilisateurs au rôle dans le Service reste à finaliser.

## 11. Technologies et outils utilisés

| Technologie | Utilisation |
|---|---|
| Microsoft Power BI | Création des tableaux de bord |
| Power Query | Nettoyage et transformation des données |
| DAX | Création des mesures et indicateurs KPI |
| Modélisation relationnelle | Organisation des tables |
| Power BI Service | Publication du rapport |
| GitHub | Hébergement et présentation du projet |

## 12. Structure du dépôt

```text
MarocTech/
│
├── 01_Data/
│   ├── clients.csv
│   ├── departements.csv
│   ├── produits.csv
│   ├── ventes.csv
│   └── employes.csv
│
├── 02_PowerBI/
│   └── MarocTech.pbix
│
├── 04_Screenshots/
│   ├── Vue.PNG
│   ├── Analyse.PNG
│   └── RHP.PNG
│
└── README.md
```

## 13. Compétences mobilisées

- Préparation et nettoyage des données.
- Contrôle de la qualité des données.
- Modélisation relationnelle.
- Langage DAX et création de KPI.
- Analyse des performances commerciales.
- Analyse des indicateurs RH.
- Conception de tableaux de bord interactifs.
- Publication et sécurité des rapports Power BI.

## 14. Conclusion

Ce projet m'a permis de mettre en pratique les différentes étapes d'un processus de Business Intelligence, depuis la préparation des données jusqu'à la conception d'un tableau de bord interactif.

Il m'a également permis de développer mes compétences en Power Query, DAX, modélisation des données et analyse métier.

---

**Type de projet :** Projet personnel  
**Domaine :** Data Analytics & Business Intelligence  
**Entreprise étudiée :** Entreprise fictive  
**Outil principal :** Microsoft Power BI
