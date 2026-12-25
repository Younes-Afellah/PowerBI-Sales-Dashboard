# AtlasTech Distribution — Analyse des ventes avec Power BI

**Qu’est-ce qui explique la hausse de 27,82 % des ventes en FY2025 ?** AtlasTech, distributeur fictif de matériel informatique, a reçu **19,17 % de commandes supplémentaires**. Dans le même temps, le montant moyen par commande a augmenté de **7,26 %**. Ces deux effets se combinent pour porter le chiffre d’affaires annuel à **58,14 millions de MAD**.

[Rapport Power BI](PowerBI-Sales-Dashboard/TP2_AtlasTech.pbix) · [Aperçu PDF](PowerBI-Sales-Dashboard/AtlasTech.pdf) · [Données Excel](PowerBI-Sales-Dashboard/Data/TP_PowerBI_Ventes.xlsx) · [22 mesures DAX](PowerBI-Sales-Dashboard/DAX/Mesures.dax) · [Tests des indicateurs](PowerBI-Sales-Dashboard/DAX/Controles.dax)

[![Ventes mensuelles, croissance annuelle, cumul et contributions par catégorie en FY2025](PowerBI-Sales-Dashboard/Screenshots/Tendances.png)](PowerBI-Sales-Dashboard/Screenshots/Tendances.png)

## Résultats par exercice

L’exercice fiscal commence le 1er juillet et se termine le 30 juin. FY2025 couvre donc juillet 2024 à juin 2025. Tous les montants sont en dirhams marocains.

| Exercice | Chiffre d’affaires (MAD) | Commandes | Lignes | Croissance annuelle |
| :--- | ---: | ---: | ---: | ---: |
| FY2023 | 33 094 271,49 | 1 081 | 2 593 | — |
| FY2024 | 45 487 050,38 | 1 346 | 3 300 | +37,45 % |
| FY2025 | 58 143 692,48 | 1 604 | 4 075 | +27,82 % |
| **Ensemble** | **136 725 014,35** | **4 031** | **9 968** | — |

- **Produits.** Les ordinateurs et le réseau apportent respectivement 6,26 et 3,43 millions de MAD supplémentaires en FY2025. Ensemble, ils expliquent **76,56 % de la hausse nette**. L’impression recule de 542 637 MAD.
- **Territoires.** Sur les trois exercices, le Maroc représente **60,03 % des ventes**. Casablanca-Settat concentre **35,39 % du chiffre d’affaires marocain**, soit **21,24 % du total**.
- **Objectifs.** En FY2025, quatre commerciaux sur neuf dépassent leur objectif. Yassine Alaoui enregistre le plus grand écart positif en valeur, avec **1 140 003 MAD** au-dessus de sa cible. Moussa Diop arrive en tête en pourcentage avec **+17,20 %**.

## Explorer les sept pages

Cliquer sur une capture pour l’ouvrir en pleine taille. La page **06 · Tendances** apparaît en tête du dépôt.

| 01 · Contrôle | 02 · Prix et volumes |
| :--- | :--- |
| [![Contrôle des ventes et des cumuls par exercice](PowerBI-Sales-Dashboard/Screenshots/Controle.png)](PowerBI-Sales-Dashboard/Screenshots/Controle.png) | [![Prix moyens et médians, lignes et commandes par catégorie](PowerBI-Sales-Dashboard/Screenshots/Prix_Volumes.png)](PowerBI-Sales-Dashboard/Screenshots/Prix_Volumes.png) |
| Suivre le cumul mensuel et vérifier sa remise à zéro en juillet. | Comparer les prix moyens et médians, puis distinguer les commandes des lignes. |
| **03 · Produits** | **04 · Objectifs** |
| [![Ventes et dispersion des prix des produits](PowerBI-Sales-Dashboard/Screenshots/Produits.png)](PowerBI-Sales-Dashboard/Screenshots/Produits.png) | [![Écarts aux objectifs, jauges et entonnoir commercial](PowerBI-Sales-Dashboard/Screenshots/Objectifs.png)](PowerBI-Sales-Dashboard/Screenshots/Objectifs.png) |
| Repérer les références qui combinent prix élevé et commandes fréquentes. | Choisir un commercial pour consulter ses jauges tout en conservant le classement de l’équipe. |
| **05 · Régions** | **07 · Analyse** |
| [![Ventes par groupe, pays et région marocaine](PowerBI-Sales-Dashboard/Screenshots/Regions.png)](PowerBI-Sales-Dashboard/Screenshots/Regions.png) | [![Arbre de décomposition et facteurs associés aux montants élevés](PowerBI-Sales-Dashboard/Screenshots/Analyse.png)](PowerBI-Sales-Dashboard/Screenshots/Analyse.png) |
| Comparer les parts nationales et mondiales sans connexion à Azure Maps. | Décomposer les ventes et explorer les facteurs associés au montant d’une ligne. |

## Ouvrir et actualiser le rapport

1. Télécharger le dépôt avec **Code → Download ZIP**, puis extraire l’archive.
2. Ouvrir [TP2_AtlasTech.pbix](PowerBI-Sales-Dashboard/TP2_AtlasTech.pbix) dans Power BI Desktop. Les données sont déjà chargées. Pour une consultation sans Power BI, utiliser [la version PDF](PowerBI-Sales-Dashboard/AtlasTech.pdf).
3. Pour actualiser les données, ouvrir **Accueil → Transformer les données → Modifier les paramètres**. Dans `FichierVentes`, remplacer la valeur par défaut `C:\Data\TP_PowerBI_Ventes.xlsx` par le chemin complet du [classeur fourni](PowerBI-Sales-Dashboard/Data/TP_PowerBI_Ventes.xlsx) sur le poste. Le nom du fichier doit être inclus.
4. Valider, appliquer les modifications et cliquer sur **Actualiser**. Les sept requêtes Power Query utilisent le même paramètre.

### Trois vérifications à reproduire

| Page | Action | Résultat attendu |
| :--- | :--- | :--- |
| Prix & volumes | Effacer le filtre d’exercice. | 4 031 commandes, 9 968 lignes et 2,47 lignes par commande. |
| Objectifs | Choisir FY2025 et Yassine Alaoui. | 12 872 003 MAD réalisés pour 11 732 000 MAD visés, soit 109,72 %. |
| Tendances | Passer de FY2025 à FY2024. | La croissance passe de 27,82 % à 37,45 %. Le ruban garde les trois exercices et la cascade compare toujours FY2025 à FY2024. |

## Modèle et calculs

Power Query prépare sept feuilles Excel. Une table de dates DAX de 1 096 jours complète le modèle. Huit relations à sens unique relient les dimensions aux tables de faits.

| Table de faits | Une ligne représente | Dimensions associées |
| :--- | :--- | :--- |
| `Sales` | Une ligne de commande | Date, Product, Region, Reseller, Salesperson |
| `Targets` | Un objectif mensuel par commercial | Date, Salesperson |
| `Pipeline` | Une étape atteinte par une opportunité | Salesperson |

**Les filtres changent le dénominateur.** Une commande peut contenir plusieurs catégories de produits. Le rapport utilise donc `DISTINCTCOUNT` pour calculer le total des commandes. Pour les régions, `ISINSCOPE` masque les pourcentages sans objet au niveau affiché.

**Le pipeline couvre toutes les périodes.** Il ne comporte pas de date. Le filtre du commercial agit sur l’entonnoir, celui de l’exercice ne s’y applique pas. Tous commerciaux confondus, 268 des 1 845 opportunités atteignent l’étape « Commande », soit **14,53 %**. La conversion affichée sur la capture concerne seulement le commercial sélectionné.

### Reproduire les calculs DAX

Dans la **vue Requête DAX** du rapport, coller puis exécuter chaque fichier séparément.

- [Mesures.dax](PowerBI-Sales-Dashboard/DAX/Mesures.dax) reprend les 22 mesures et renvoie une synthèse par exercice. Les définitions restent locales à la requête.
- [Controles.dax](PowerBI-Sales-Dashboard/DAX/Controles.dax) compare huit résultats aux valeurs de référence du classeur fourni. Un changement de données peut modifier ces résultats.

Le modèle calcule le cumul depuis juillet avec `TOTALYTD` et compare les ventes à celles de la période précédente avec un décalage de douze mois. La croissance reste vide pour FY2023, faute d’historique antérieur.

---

Projet pédagogique réalisé à partir du jeu de données fictif du TP « Power BI, visualisations avancées et calculs DAX ». Les montants et les personnes du scénario servent à l’apprentissage. Les influenceurs clés indiquent des associations statistiques et ne démontrent pas un lien de causalité.
