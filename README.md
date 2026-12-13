# Cartographie de la susceptibilité aux inondations — notebook universel

[![Ouvrir dans Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/geomatic-web/inondation/blob/main/Notebook_inondations.ipynb)

Un seul notebook Python (Google Colab) qui produit, pour **n'importe quelle zone d'étude**, une carte d'aléa d'inondation, une carte de vulnérabilité, une carte de risque et un **rapport Word** automatique. Vous déposez vos couches dans un `.zip` : le notebook reconnaît chaque couche d'après son nom et **ignore celles qui manquent** (par exemple la pédologie).

## Ce que fait le notebook

1. Charge la zone d'étude et repère les pixels CHIRPS (~5 km) qui la couvrent.
2. Télécharge la pluie journalière **CHIRPS v3** et calcule des indices de pluies extrêmes (Rx1day, Rx3day, R95p, niveaux de retour de Gumbel).
3. Dérive du **MNT** la pente, le TWI, le HAND et la distance aux cours d'eau (le MNT est téléchargé automatiquement s'il manque).
4. Cartographie la susceptibilité par **AHP** (somme pondérée) ou **Random Forest**.
5. Valide la carte avec l'inventaire d'inondations (AUC, validation croisée par blocs spatiaux).
6. Analyse corrélations, VIF et **indices de Moran** (global et local, à plusieurs échelles).
7. Calcule l'exposition (population **WorldPop**, routes), la vulnérabilité et le **risque = aléa × vulnérabilité**.
8. Teste la robustesse aux poids (Monte Carlo) et exporte le rapport `.docx`.

## Démarrage rapide

1. Cliquez sur le bouton **Ouvrir dans Colab** ci-dessus.
2. Préparez un fichier `.zip` avec vos couches (voir ci-dessous).
3. Dans la cellule **1. Paramètres**, laissez `DONNEES = None`.
4. Exécutez les cellules dans l'ordre. Colab vous demandera de téléverser le `.zip`.
5. Récupérez les résultats dans le dossier `resultats_inondation` et le rapport `rapport_inondation.docx`.

## Couches à fournir

Le rôle de chaque fichier est deviné d'après son **nom**. Un fichier ne sert qu'une fois : lisez le tableau de détection affiché par le notebook.

| Rôle | Obligatoire | Mots reconnus dans le nom |
| --- | --- | --- |
| Zone d'étude (polygone) | Oui | limite, aoi, etude, contour, boundary, bassin, commune |
| Inventaire des inondations (points ou polygones) | Non, mais nécessaire à la validation et au Random Forest | inond, flood, inventaire, echantillon, sinistre |
| Cours d'eau (lignes) | Non | cours_eau, hydro, riviere, river, stream, thalweg |
| Occupation du sol (polygones ou raster) | Non | classification, occupation, landcover, lulc, cover |
| Pédologie (polygones ou raster) | Non | dolog, pedo, soil, sol |
| Routes (lignes) | Non | route, road, voie, chaussee |
| Équipements (écoles, santé) | Non | ecole, sante, hopital, csps, marche |
| MNT (raster) | Non, téléchargé sinon | mnt, dem, srtm, alti, elevation |
| Population (raster) | Non, WorldPop sinon | worldpop, pop, ppp |

Formats vecteur : `.shp`, `.gpkg`, `.geojson`, `.gml`, `.kml`. Raster : `.tif`.

## Paramètres principaux

Tout se règle dans la cellule **1. Paramètres**.

| Paramètre | Rôle |
| --- | --- |
| `METHODE` | `"AHP"`, `"RF"` ou `"auto"` (Random Forest si un inventaire existe) |
| `POIDS` | Poids AHP de chaque facteur (normalisés automatiquement) |
| `INDICE_PLUIE` | Indice de pluie utilisé, par exemple `"Rx1day_T10"` |
| `PERIODE_DEBUT`, `PERIODE_FIN` | Période CHIRPS téléchargée |
| `CHAMP_SOL`, `SCORES_SOL` | Colonne de classes et scores 0–1 de la pédologie |
| `POIDS_VULNERABILITE` | Poids population, bâti, routes, équipements |
| `SEUILS_RISQUE` | Bornes des 5 niveaux de risque (choix de l'analyste) |
| `DOSSIER_CHIRPS_LOCAL` | Dossier de fichiers CHIRPS déjà téléchargés |

## Facteurs ignorés : c'est voulu

Le journal d'exécution indique toujours pourquoi un facteur est écarté :

- **Pluie** : si son étendue spatiale est inférieure à l'incertitude IC90 de l'indice (CHIRPS fait ~5 km), `TESTER_PLUIE_IC`.
- **Occupation du sol** : retirée de l'aléa car utilisée dans la vulnérabilité, `RETIRER_OCCUPATION_DE_L_ALEA`.
- **Sol** : « constant sur la zone » si la couche ne varie pas. Vérifiez `CHAMP_SOL` et `SCORES_SOL`.

## Limites

- CHIRPS journalier (~5 km) lisse les extrêmes sur un jour ; comparez avec une station locale si possible.
- Moran et corrélations décrivent des associations, pas des causes.
- L'AUC mesure la concordance avec l'inventaire, qui est lui-même incomplet.
- Les scores par défaut de l'occupation du sol et de la pédologie sont à vérifier.

## Données et crédits

- Pluie : CHIRPS v3, Climate Hazards Center.
- Population : WorldPop (www.worldpop.org), Université de Southampton, licence CC BY 4.0.
- MNT : SRTM ou Copernicus GLO-30.

## Tutoriel vidéo

Tutoriel complet (moins de 15 minutes) sur la chaîne YouTube **CEFOGIA** : [lien à ajouter].

## Licence

À compléter (par exemple MIT pour le code, CC BY 4.0 pour la documentation).

## Auteur

Jean-Baptiste Kibora, expert SIG, ANPTIC (Burkina Faso).
