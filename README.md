## 1. Chargement et Inspection du Schéma

![Chargement & Inspection du schéma](screenshots/01_chargement_inspection_schema.png)
![Chargement & Inspection du schéma](screenshots/01bis_chargement_inspection_schema.png)

## 2. Ingestion & Aplatissement du schéma JSON
![Aplatissement de la structure data et explode des genres](screenshots/02_aplatissement_schema.png)


* **Volume initial :** **55 691** entrées chargées depuis S3 (`steam_game_output.json`) via PySpark (`spark.read.json`), avec les attributs imbriqués dans la colonne structurée `data`.
* **Extraction & Typage (`getField`) :** aplatissement des métadonnées clés (éditeur, développeur, date et âge requis, prix, avis positifs/négatifs, joueurs simultanés `ccu` et plateformes `windows` / `mac` / `linux`), conversion des prix en dollars (`price_usd`) et calcul du ratio d'avis positifs (`positive_ratio`).
* **Exploitation des genres (`explode`) :** éclatement de la colonne `genre` (`157 110` lignes `jeu × genre`) pour analyser finement les catégories sans biaiser les agrégations.


## 3. Analyse Macro du marché Steam
![Analyse Macro : éditeurs, sorties annuelles et restrictions d'âge](screenshots/03_analyse_macro_1.png)
![Analyse Macro : éditeurs, sorties annuelles et restrictions d'âge](screenshots/03_analyse_macro_2.png)
![Analyse Macro : éditeurs, sorties annuelles et restrictions d'âge](screenshots/03_analyse_macro_3.png)

* **Éditeurs & Meilleurs jeux :** volumes publiés, qualité moyenne des avis et titres les mieux évalués (avec filtre d'avis minimum pour éviter les jeux à 1 ou 2 votes).
* **Chronologie & Effet Covid :** évolution des sorties annuelles (2012–2024) pour repérer les pics d'activité ou les creux liés à la période Covid.
* **Prix & Promotions :** part de jeux gratuits, prix moyen des jeux payants et part des titres actuellement en remise.
* **Langues & Restrictions d'âge :** langues les plus fréquentes et poids des jeux interdits aux moins de 16 ou 18 ans.


## 4. Analyse des Genres sur Steam
![Analyse des Genres : volume, ratio d'avis positifs, éditeurs et potentiel lucratif](screenshots/04_analyse_genres.png)

* **Genres les plus représentés :** volumes de titres par genre après `explode` sur `df_genres`.
* **Qualité perçue (ratio positif/négatif) :** genres offrant le meilleur taux d'avis positifs (avec un seuil minimum d'avis pour écarter les micro-échantillons).
* **Spécialisation des éditeurs :** genres de prédilection des principaux éditeurs.

## 5. Analyse des Plateformes (Windows, Mac, Linux)
![Disponibilité des jeux par plateforme et croisement Plateformes × Genres](screenshots/05_analyse_plateformes.png)

* **Répartition globale :** part des jeux disponibles sur Windows, Mac et Linux, ainsi que le niveau de multi-plateforme.
* **Croisement Plateformes × Genres :** genres les plus présents sur Mac ou Linux (en plus de Windows) pour orienter les choix techniques et de portage d'Ubisoft.


## 6. Recommandations pour Ubisoft
![Synthèse des genres principaux sur Steam](screenshots/06_recommandations_ubisoft.png)

* **Le genre :** viser un genre qui attire du monde et garde de bons avis, sans partir sur un marché déjà saturé pour rien.
* **Le prix :** caler le prix sur ce qui se fait dans le genre et prévoir des promos régulières pour relancer les ventes.
* **Les plateformes et langues :** sortir sur Windows en priorité, regarder Mac/Linux si ça a du sens, et traduire dans les langues principales de Steam.
* **Limite :** c'est une photo du catalogue Steam à un instant T (55 691 entrées), donc à lire comme un repère de tendance, pas une vérité absolue.

