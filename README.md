# 12_26--1--DataFoot

⚽ Analyse des performances d'une saison de football amateur

🎯 Contexte et objectifs du projet

Ce projet consiste à analyser les données statistiques d'une équipe de football amateur sur une saison afin d'accompagner le staff technique dans sa prise de décision. L'objectif est de dépasser la simple lecture des statistiques brutes pour évaluer la gestion de l'effectif, l'efficacité réelle des joueurs et les leviers d'amélioration pour la saison suivante.

Questions métier posées

Temps de jeu et rotation : Comment le temps de jeu est-il réparti au sein de l'effectif ?

Efficacité offensive réelle : Quels joueurs sont les plus décisifs une fois leurs statistiques ramenées au temps de jeu effectif (par 90 minutes) ?

Impact du lieu : Observe-t-on un écart de performance entre les matchs à domicile et les déplacements à l'extérieur ?

Discipline : Quel est le profil disciplinaire par poste ?

🛠️ Outils et compétences mobilisés

Outil principal : Microsoft Excel / Google Sheets

Techniques appliquées :

Audit et nettoyage de données brutes (gestion des doublons, valeurs manquantes, harmonisation de texte, règles métier).

Création d'indicateurs calculés (Feature Engineering via SI, SIERREUR, NOMPROPRE).

Exploration multidimensionnelle via Tableaux Croisés Dynamiques (TCD).

Data storytelling et visualisation (graphiques à barres et histogrammes).

🧹 Méthodologie : Préparation et nettoyage des données

Afin de garantir l'intégrité des données, le classeur a été structuré en trois onglets distincts (01_RAW, 02_CLEAN, 03_ANALYSE) pour ne jamais altérer la source brute.

Anomalies détectées et corrigées

Suppression des doublons : Élimination d'une ligne saisie en double pour le joueur L. Martin lors du match M01 afin d'éviter de fausser son total de minutes et de buts.

Uniformisation de la casse : Harmonisation de la colonne Poste (correction de "milieu" en "Milieu") pour éviter la fragmentation des catégories lors des regroupements.

Correction d'une incohérence métier : Sur le match M06, le défenseur T. Bernard affichait 2 cartons jaunes sans carton rouge associé. Conformément aux règles du football, son statut a été corrigé à 1 carton rouge.

Gestion des valeurs manquantes : Sur le match M05, le temps de jeu de L. Martin était manquant. La cellule a été conservée vide (plutôt que remplacée par 0) et encadrée par une fonction SIERREUR afin de ne pas biaiser le calcul de sa moyenne par 90 minutes.

Indicateurs créés (Feature Engineering)

Actions_Decisives : Somme des buts et des passes décisives par match.

Points_Match : Conversion du résultat (V, N, D) en valeur comptable (3, 1, 0).

Contribution_90min : Ratio (Actions_Decisives / Minutes_Jouees) * 90 permettant de comparer équitablement titulaires et remplaçants.

📊 Principaux enseignements (Insights)

L'impact des remplaçants (Cas de S. Leroy) : Bien que disposant d'un temps de jeu limité par rapport aux titulaires habituels, S. Leroy affiche le meilleur ratio d'actions décisives par 90 minutes. Il représente un profil idéal de « super-sub » en fin de rencontre, voire un candidat à davantage de titularisations.

Un profil disciplinaire cohérent avec les postes : Les défenseurs concentrent la majorité des avertissements et expulsions, ce qui reflète leur exposition directe aux duels défensifs.

Un fort contraste Domicile / Extérieur : L'équipe affiche une solidité remarquable à domicile mais peine à ramener des points lors des déplacements, ce qui constitue le principal axe de progression collectif.

⚠️ Limites méthodologiques et pistes d'amélioration

Granularité des données : La table analysée étant structurée au niveau Joueur × Match (plusieurs lignes par rencontre), le calcul de la moyenne de points par lieu est pondéré par le nombre de joueurs renseignés sur chaque feuille de match. Action recommandée : isoler une table de dimension dédiée aux matchs (Match_ID unique) pour obtenir la moyenne de points exacte par rencontre.

Taille de l'échantillon : Les ratios par 90 minutes des joueurs ayant peu joué (comme S. Leroy) restent sensibles à la variance sur un faible volume de minutes et devront être confirmés sur une saison complète.

Prochaine étape : Automatiser ce flux de nettoyage et d'analyse sous Python (pandas) et croiser les données avec la charge d'entraînement hebdomadaire pour anticiper la fatigue musculaire.
