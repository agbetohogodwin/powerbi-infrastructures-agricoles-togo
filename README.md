# Tableau de bord Power BI des infrastructures agricoles du Togo

Projet personnel réalisé en auto-formation par **AGBETOHO Yawovi Godwin**, ingénieur agronome / Data analyst.

Ce tableau de bord recense les infrastructures agricoles du Togo par région, préfecture et canton. Il calcule un indice de dotation pour 363 cantons et repère les cantons prioritaires pour de nouvelles infrastructures.

## Pages du rapport

| Page | Contenu |
| --- | --- |
| Vue d'ensemble | Totaux nationaux : 3004 établissements d'élevage, 36 abattoirs, 141 sites de pisciculture, 611 retenues d'eau, 300 digues et barrages. Indice de dotation moyen des cantons par région. |
| Élevage et transformation | Élevage et abattoirs par région, ratio élevage par abattoir |
| Eau et pisciculture | Digues, retenues d'eau et sites piscicoles par région |
| Indice de dotation | Carte des cantons par classe de dotation, top 10 des cantons les mieux dotés, cantons prioritaires, table détaillée par canton |
| Apport du secteur agricole | Valeur ajoutée de l'agriculture, de la sylviculture et de la pêche (Banque mondiale) : croissance, part du PIB, valeur en USD constants de 2015, valeur par travailleur |

## Captures d'écran

![Vue d'ensemble](captures/01_vue_ensemble.jpg)
![Élevage et transformation](captures/02_elevage_transformation.jpg)
![Eau et pisciculture](captures/03_eau_pisciculture.jpg)
![Indice de dotation](captures/04_indice_dotation.jpg)
![Apport du secteur agricole](captures/05_apport_secteur_agricole.jpg)

## Méthode de l'indice

1. Comptage par canton des établissements de chaque source : élevage, abattoirs, pisciculture, retenues d'eau, digues.
2. Transformation LOG(1 + valeur), pour éviter que l'élevage (3004) écrase les abattoirs (36).
3. Normalisation min-max sur les 363 cantons, fixe quel que soit le filtre actif.
4. Somme pondérée : eau 37,0 %, élevage 22,7 %, pisciculture 20,2 %, digues 10,6 %, abattoirs 9,6 %. Ces poids viennent de poids initiaux ajustés par l'écart-type de chaque dimension.
5. Quatre classes selon l'écart à la moyenne nationale : moins dotés, sous-dotés, moyennement dotés, relativement mieux dotés.

Résultat : l'indice varie de 0,03 à 0,80. Gadja (0,80) et Amoussou-Kopé (0,66) arrivent en tête. Les cantons les mieux dotés se concentrent autour de la préfecture de Zio, les moins dotés dans le nord.

La méthode complète, avec ses limites, est dans [methodologie-indice-dotation-agricole.docx](methodologie-indice-dotation-agricole.docx).

## Limites principales

- L'indice mesure une dotation brute en infrastructures, pas une résilience climatique.
- Aucune pondération par population ou superficie.
- Environ 33 cantons sans aucune donnée d'infrastructure sont absents du calcul.
- 26 cantons partagent le même score (un seul établissement d'élevage) et ne peuvent pas être départagés.

## Données

- Infrastructures : geodata.gouv.tg (élevage, abattoirs, pisciculture, retenues d'eau collinaires, digues et petits barrages)
- Valeur ajoutée agricole : Banque mondiale
- Limites des cantons : GADM, 2021

## Outils

Power BI Desktop, Power Query, DAX, visuel Shape Map avec fond de carte TopoJSON des cantons.

## Fichiers

- `Dashboard.pbix` : fichier Power BI (s'ouvre avec Power BI Desktop, gratuit).
- `methodologie-indice-dotation-agricole.docx` : méthodologie détaillée.
- `captures/` : captures d'écran des cinq pages.
