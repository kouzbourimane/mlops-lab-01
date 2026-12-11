# MLOps Lab 01 - Churn Prediction

## Description
Ce projet met en place un pipeline MLOps minimal pour prédire le churn des clients.

## Technologies utilisées
- Python
- Scikit-learn
- FastAPI
- Pandas
- Git

## Fonctionnalités
- Entraînement d'un modèle de Machine Learning.
- Évaluation du modèle.
- Gestion des versions du modèle avec un registry.
- API FastAPI pour les prédictions.
- Monitoring des prédictions.

## Lancement de l'API

```bash
uvicorn src.api:app --reload
```

## Documentation API

Ouvrir : http://127.0.0.1:8000/docsCI experiment 
