# Workshop MLflow

Initiation au suivi d'expériences avec MLflow, sur le jeu de données `breast_cancer` de scikit-learn : régression logistique et arbre de décision, comparaison des runs et rechargement d'un modèle.

## Installation (Windows, PowerShell)

```powershell
python -m venv venv
venv\Scripts\python -m pip install -r requirements.txt
```

## Utilisation

Exécuter `initiation-MLflow.ipynb` avec le noyau du `venv`, puis lancer l'interface :

```powershell
venv\Scripts\mlflow ui --backend-store-uri sqlite:///mlflow.db
```

Ouvrir http://127.0.0.1:5000.
