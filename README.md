# Assurance-sante — Analyse exploratoire et prédiction des charges médicales

## Objectif du projet
Analyser les facteurs influençant les charges médicales (`charges`) à partir du jeu de données d'assurance santé (`insurance.csv`) et comparer des modèles de régression pour prédire ces coûts.

## Structure du dépôt
- `datasets/` : jeu de données (`insurance.csv`)
- `figures/` : visualisations générées lors de l'analyse exploratoire (`.png`)
- `Analyse-Assurance-Sante.ipynb` : notebook complet (exploration, statistiques par région, modélisation et recommandations)
- `packages.txt` : dépendances Python du projet
- `README.md` : présentation et synthèse des résultats

## Résultats clés et modélisation
- **Impact des variables :** le tabagisme (`smoker`) et l'indice de masse corporelle (`bmi`) constituent les principaux leviers d'augmentation des charges médicales, avec des moyennes supérieures aux médianes en raison de profils à coûts élevés.
- **Comparaison des modèles :** sur l'échantillon de test, **Random Forest** surpasse nettement la **Régression Linéaire** (MAE ≈ `2563.57`, RMSE ≈ `4594.50`, R² ≈ `0.864`).

## Recommandations tarifaires
- **Tabagisme :** mettre en place une majoration tarifaire ciblée pour les fumeurs tout en proposant des programmes d'accompagnement à l'arrêt du tabac.
- **Profils à risque (`bmi` élevé / âge) :** ajuster les segments tarifaires selon le niveau de risque et encourager la prévention santé.
