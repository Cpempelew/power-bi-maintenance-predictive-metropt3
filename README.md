# Pilotage de la maintenance prédictive ferroviaire avec Power BI

Ce projet présente un dashboard Power BI dédié à la maintenance prédictive sur le dataset public **MetroPT-3**.

## Objectif métier

L’objectif est d’aider les métiers ferroviaires à détecter les signaux d’alerte et à visualiser les conditions associées aux incidents sur réseau.

## Source et volume

- Source publique : **MetroPT-3**
- Volume analysé : **1 516 948 relevés capteurs**

## Outils utilisés

- Power BI Desktop
- Power Query
- DAX
- Modélisation en étoile

## Principales étapes du projet

1. Compréhension du besoin métier et du dataset
2. Préparation et filtrage des données dans Power Query
3. Construction d’un modèle en étoile optimisé
4. Création de mesures DAX clés pour l’analyse d’incidents
5. Conception du dashboard final dans Power BI
6. Export du livrable PDF et capture d’écran

## Résultats principaux

- **4 incidents documentés**
- **87,48 heures cumulées d’incident**
- **1,97 % des relevés associés aux incidents**
- **Taux sous charge de 99,49 % pendant les incidents contre 14,38 % hors incident**
- **Température moyenne supérieure de 13,22 °C pendant les incidents**
- **Intensité moyenne supérieure de 3,55 A**
- **Pression TP2 supérieure de 6,88 bar**

> Ces écarts montrent des associations entre indicateurs et incidents, mais ne prouvent pas une relation de causalité.

## Livrables

- Dashboard Power BI : `dashboard/Dashboard_Maintenance_Predictive_MetroPT3_v03_FINAL.pbix`
- PDF du livrable : `docs/Dashboard_Mainteance_Predictive_MetroPT3.pdf`
- Capture d’écran : `images/Dashboard_Maintenance_Predictive_Apercu.png`
- Document de cadrage métier : `docs/01_Cadrage_Metier_MetroPT3.docx`

## Consultation

Ouvrez le PDF dans `docs/` pour visualiser le rendu final, puis ouvrez le fichier Power BI dans `dashboard/` pour explorer les données et les mesures.

## Auteur

- **Cpempelew** (GitHub)

## Dataset public

Ce projet utilise le dataset public MetroPT-3.
