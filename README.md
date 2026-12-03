# Analyse exploratoire des films Netflix des années 1990

## Contexte et Objectif
Ce projet consiste en une analyse exploratoire de données (EDA) réalisée sur le catalogue de Netflix. L'objectif est d'étudier les caractéristiques des films sortis durant la décennie 1990 (1990–1999) afin d'en dégager les tendances principales en termes de durée et de genre, dans le cadre d'une étude sur les productions nostalgiques.

## Jeu de données
L'analyse s'appuie sur le fichier `netflix_data.csv`, qui recense les films et séries disponibles sur la plateforme. Les principales variables exploitées dans ce projet sont :
- `type` : catégorie du programme (Film ou Série)
- `release_year` : année de sortie initiale du programme
- `duration` : durée du film en minutes
- `genre` : genre cinématographique principal

## Technologies et Méthodologie
- **Langage :** Python
- **Bibliothèques :** `Pandas` (manipulation et filtrage des données), `Matplotlib` (visualisation graphique)

**Étapes de l'analyse :**
1. **Filtrage des données :** Sélection exclusive des programmes de type `Movie` sortis entre 1990 et 1999 inclus.
2. **Visualisation :** Création d'un histogramme pour observer la distribution des durées des films sur cette période.
3. **Analyse statistique :** Calcul du mode pour identifier la durée la plus fréquente et filtrage conditionnel pour dénombrer les films d'action de courte durée.

## Résultats clés
- **Durée la plus fréquente :** Le calcul du mode établit la durée standard des films des années 1990 à **94 minutes** (avec une forte concentration visuelle autour de 100 minutes sur l'histogramme).
- **Films d'action courts :** Seulement **7 films** du genre *Action* durent moins de 90 minutes sur cette décennie, ce qui montre que le cinéma d'action des années 1990 privilégiait des formats plus longs.

## Auteur
**Quevine Geronime E. KOUKOUDOUI**  
Étudiante en L3 Mathématiques, Informatique et Applications — Université d'Abomey-Calavi 
