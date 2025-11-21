# D-ploiement-IA

Bienvenue dans le dépôt `D-ploiement-IA` — un recueil de notebooks et d'instructions pour construire, entraîner et déployer des pipelines d'apprentissage automatique sur CPU et GPU.

## Résumé

Ce dépôt contient deux notebooks principaux qui illustrent des pipelines de bout en bout : préparation des données, entraînement, évaluation et pistes de déploiement. L'objectif est de fournir aux followers une vue pédagogique et aux experts un point de départ reproductible et extensible pour des expérimentations sur CPU et GPU.

## Structure du dépôt

- `Notebook 1 _ Pipelines CPU  by MPIGA Jesse.ipynb` : pipeline optimisé pour exécution sur CPU (préprocessing, entraînement léger, évaluation).
- `_Notebook_2_Pipelines_GPU_by_MPIGA_Jesse.ipynb` : pipeline conçu pour tirer parti d'accélération GPU (batch plus grand, entraînement plus poussé, optimisation GPU).
- `README.md` : ce fichier — explication, instructions et recommandations.

## Prérequis

- Python 3.8+ recommandé.
- Environnements isolés : `conda` ou `venv`.
- (Optionnel) Accès à un GPU pour exécuter le notebook GPU.

Si un fichier `requirements.txt` n'est pas encore présent, créer un environnement et installer les dépendances nécessaires avant d'exécuter les notebooks.

Exemple (PowerShell) :

```powershell
conda create -n dploi-ia python=3.9 -y
conda activate dploi-ia
pip install -r requirements.txt
jupyter notebook
```

Si vous n'utilisez pas `conda` :

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m notebook
```

## Environnement recommandé : Google Colab

Ce dépôt peut être exécuté facilement depuis Google Colab — pratique pour les followers et les experts qui n'ont pas de GPU local. Voici les étapes clés pour utiliser Colab :

- Ouvrir Colab et choisir `File > Open notebook > GitHub`, puis fournir l'URL du dépôt (`https://github.com/mpigajesse/D-ploiement-IA`) et ouvrir le notebook souhaité.
- Configurer l'accélérateur matériel : `Runtime > Change runtime type > Hardware accelerator` → sélectionner `GPU`.
- Monter Google Drive pour sauvegarder les modèles et charger des jeux de données plus volumineux :

```python
from google.colab import drive
drive.mount('/content/drive')
```

- Installer les dépendances (si un `requirements.txt` est présent dans le dépôt, installez-le depuis l'URL brute GitHub) :

```python
!pip install -r https://raw.githubusercontent.com/mpigajesse/D-ploiement-IA/main/requirements.txt
```

- Si `requirements.txt` n'existe pas, installez seulement les paquets nécessaires (exemples courants) :

```python
!pip install torch torchvision pandas scikit-learn matplotlib seaborn
```

- Enregistrez les modèles directement dans votre Drive, par exemple : `/content/drive/MyDrive/mon_projet/models/`.

Remarques : Colab fournit un GPU partagé — pour des entraînements longs ou intensifs, préférez un environnement dédié (machine locale, cloud payant ou un runtime Colab Pro/Pro+).

## Usage rapide

- Ouvrir Jupyter dans le dossier du dépôt et lancer le notebook correspondant (`Notebook 1 ...` pour CPU, `_Notebook_2...` pour GPU).
- Suivre les cellules dans l'ordre : préprocessing → entraînement → évaluation → exportation du modèle.
- Adapter les chemins de données et les paramètres (batch size, epochs) selon votre matériel.

## Notes pour les followers

- Ce dépôt est destiné à montrer une méthodologie claire : expliquer chaque étape, donner des visualisations d'entraînement et des métriques d'évaluation simples.
- Les notebooks sont pédagogiques : n'hésitez pas à les forker, expérimenter avec d'autres jeux de données ou modèles et partager vos résultats.

## Notes pour les experts

- Reproductibilité : versionnez vos datasets et sauvegardez les hyperparamètres pour réexécution précise.
- Suivi d'expériences : intégrer MLflow/Weights & Biases pour comparaisons systématiques.
- Déploiement : conteneuriser le modèle (Docker), exposer une API (FastAPI, Flask) ou utiliser des services managés (Azure/AWS/GCP) selon les contraintes de production.
- Performance GPU : activer mixed precision, profiler les goulots d'étranglement I/O et ajuster le préfetch/batching.

## Prochaines étapes suggérées

- Ajouter un `requirements.txt` détaillé ou un `environment.yml` pour `conda`.
- Fournir un notebook de démonstration d'inférence et un exemple d'API de déploiement.
- Ajouter des exemples de données ou des scripts de préparation de données si possible.

## Contribuer & Contact

- Auteur : MPIGA Jesse (`mpigajesse` sur GitHub).
- Pour questions, suggestions ou contributions : ouvrir une issue ou créer une pull request.

Merci d'explorer ce dépôt — dites-moi si vous voulez que je génère le `requirements.txt`, que j'ouvre les notebooks et que j'exécute quelques cellules pour valider l'exécution locale.
