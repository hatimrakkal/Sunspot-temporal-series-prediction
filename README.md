# Analyse et Prévision de l'Activité Solaire (Séries Temporelles)

## Description du Projet
Ce projet est dédié à l'étude statistique et à la modélisation prédictive d'une série chronologique historique représentant **325 ans de données annuelles** sur le nombre de tâches solaires. L'objectif est d'analyser la dynamique cyclique de l'activité solaire et de formuler des prévisions robustes à court terme.

## Démarche Méthodologique (Box-Jenkins)
Le projet applique rigoureusement le protocole de Box et Jenkins pour la modélisation des séries temporelles :
1. **Analyse Descriptive et Traitement :** Identification de la structure globale de la série et détection des valeurs aberrantes (pics d'activité historiques).
2. **Stabilisation de la Variance :** Application d'une transformation mathématique (racine carrée) pour stabiliser la variance non constante, validée statistiquement par un **test de Bartlett**.
3. **Stationnarisation :** Vérification de la stationnarité en moyenne à l'aide du **test augmenté de Dickey-Fuller (ADF)**, menant à une intégration d'ordre 1 $I(1)$ par différenciation première.
4. **Identification et Sélection :** Analyse des fonctions d'autocorrélation (ACF/PACF) et mise en concurrence de modèles ARIMA. L'optimisation a été guidée par la minimisation des critères d'information **AIC** et **BIC**.
5. **Validation :** Vérification de la conformité et de l'indépendance des résidus (comportement de bruit blanc) à l'aide du **test de Ljung-Box**.

## Résultats Clés
- Sélection du modèle optimal : **ARIMA(2,1,3)**.
- Performance de prévision : Obtention d'un score **MAPE (Mean Absolute Percentage Error) de 11,7 %** sur l'échantillon de test, garantissant une forte fiabilité des prédictions.
- Génération des prévisions d'activité pour les horizons futurs (2025-2029).

## Technologies Utilisées
- Python 3
- NumPy, Pandas
- Statsmodels (génération et tests ARIMA)
- Matplotlib, Seaborn
