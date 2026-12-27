# Prédiction de la résiliation des clients télécom (churn)

Identifier à l'avance les clients susceptibles de résilier, pour cibler les actions de fidélisation.

## Données
[Telco Customer Churn (IBM)](https://github.com/IBM/telco-customer-churn-on-icp4d) : 7043 clients, 21 variables, 26,5 % de résiliations.

## Démarche
- Exploration et nettoyage des données
- Prétraitement avec `Pipeline` (OneHotEncoder, StandardScaler), sans fuite de données
- Comparaison de 6 modèles : Random Forest, AdaBoost, Gradient Boosting, XGBoost, SVM linéaire et RBF
- Optimisation par validation croisée stratifiée (GridSearchCV, RandomizedSearchCV)
- Sauvegarde du meilleur modèle avec `joblib`

## Résultats (Random Forest optimisé, jeu de test)

| Recall | Precision | F1-score | ROC-AUC |
|---|---|---|---|
| 0,786 | 0,528 | 0,632 | 0,844 |

Le modèle repère environ **4 départs sur 5**. En contrepartie, près d'une alerte sur deux est une fausse alerte.
Les quatre meilleurs modèles ont des performances très proches.

## Facteurs associés à la résiliation
Contrat mensuel, fibre optique, absence de support technique et paiement par chèque électronique.

## Technologies
Python, pandas, scikit-learn, XGBoost, matplotlib, JupyterLab

## Exécution
    pip install pandas scikit-learn xgboost matplotlib scipy joblib jupyterlab
    python -m jupyterlab

Ouvrir `churn_telco.ipynb`, puis **Run → Run All Cells**.

## Auteur
**Kouakou Konan Jordan**, Master 2 Data / Intelligence Artificielle (UPB)
