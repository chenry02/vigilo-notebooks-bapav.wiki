Ce notebook Python est conçu pour extraire, traiter et analyser des données de diverses sources API, principalement axées sur les incidents et les points d'intérêt (POI) dans différentes localisations. Les bibliothèques utilisées incluent `requests` pour les requêtes HTTP, `json` pour la manipulation des données JSON, `pandas` pour la gestion des DataFrames, `overpy` pour l'interaction avec l'API Overpass d'OpenStreetMap, et `geopy` pour les calculs de distances géographiques.

## Importation des Bibliothèques
Les bibliothèques essentielles sont importées pour permettre les opérations de requêtes, le traitement des données et les analyses géospatiales.

## Localisation des Données
Un dictionnaire `dict_association_localisation` est défini pour mapper diverses localisations aux URLs de leurs API respectives. Un DataFrame `df_localisation` est ensuite créé pour afficher ces localisations de manière structurée.

## Récupération des Catégories
Les catégories disponibles sont récupérées depuis une API et converties en un dictionnaire `categories_dict`. Ce dictionnaire est ensuite transformé en DataFrame `df_categories` pour faciliter l'affichage et la manipulation.

## Stockage des types de Points d'Intérêt (POI)
Un dictionnaire `poi_dict` est créé pour stocker manuellement les différents types de points d'intérêt possibles. Ce dictionnaire est ensuite converti en DataFrame `df_poi` pour pourvoir le manipuler plus facilement.

## Filtres de Recherche
Plusieurs filtres de recherche sont définis pour affiner les données :
- `location_filter` pour filtrer par localisation.
- `date_debut` et `date_fin` pour filtrer par dates spécifiques.
- `category_filter` pour filtrer par catégories spécifiques.
- `poi_names` pour spécifier les points d'intérêt à rechercher.
- `central_lat`, `central_lon`, et `delta` pour définir les coordonnées centrales et la zone de recherche.

## Fonction de Collecte des Données
La fonction `data_collection` est définie pour collecter les données depuis l'API en fonction des filtres spécifiés. Les données sont chargées dans un DataFrame pandas, et les colonnes pertinentes sont renommées et filtrées par dates si nécessaire.

## Récupération et Traitement des Données des POI effectifs
La fonction `fetch_poi_data` utilise l'API Overpass pour récupérer les données des points d'intérêt dans une zone spécifiée par une bounding box (défini par `central_lat`, `central_lon`, et `delta`). La fonction `process_poi_data` traite ces données pour extraire les informations pertinentes et les stocker dans un dictionnaire qui est ensuite converti en DataFrame `df_poi`. De cette manière, à partir du dataframe qui stocke les différents types de points d'intérêt possibles dans une ville, on récupère les informations (coordonées GPS, nom) sur les points d'intérêt effectivement existents dans la zone requêtée.

## Sauvegarde des Données
Les DataFrames contenant les données des incidents (`df_incidents`) et des points d'intérêt (`df_poi`) sont sauvegardés dans des fichiers CSV pour une utilisation ultérieure.

## Résumé
Ce notebook permet de collecter, filtrer et analyser des données provenant de multiples API pour diverses localisations et catégories d'incidents, ainsi que de récupérer et traiter des données sur les points d'intérêt dans une zone géographique définie. Les données sont ensuite sauvegardées dans des fichiers CSV pour faciliter les analyses et l'exploitation future.
