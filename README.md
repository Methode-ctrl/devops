# Nom du Projet

Courte description du projet (1-2 phrases) : ce qu'il fait et pourquoi.

## Sommaire

- [Description](#description)
- [Structure du projet](#structure-du-projet)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Tests](#tests)
- [CI/CD](#cicd)
- [Contribution](#contribution)
- [Licence](#licence)

## Description

Projet Django réalisé dans le cadre du cours DevOps (UPG). Explique ici le
contexte, l'objectif fonctionnel et les technologies principales utilisées.

## Structure du projet

```
DEVOPS/
├── .github/
│   └── workflows/
│       └── ci.yml          # pipeline CI (lint + tests)
├── devopscour/               # projet Django (contient settings.py)
├── env/                       # virtualenv (ignoré par git)
├── .gitignore
├── LICENSE
├── manage.py
├── pytest.ini                 # configuration pytest-django
├── requirements.txt
└── README.md
```

## Installation

**Windows (PowerShell) :**

```powershell
git clone https://github.com/<utilisateur>/<depot>.git
cd <depot>
python -m venv env
.\env\Scripts\Activate.ps1
pip install -r requirements.txt
```

**Linux/macOS :**

```bash
git clone https://github.com/<utilisateur>/<depot>.git
cd <depot>
python3 -m venv env
source env/bin/activate
pip install -r requirements.txt
```

## Utilisation

```bash
python manage.py migrate
python manage.py runserver
```

## Tests

Les tests unitaires sont exécutés avec `pytest` (via `pytest-django`) :

```bash
pytest -v
```

Le linting est assuré par `ruff` :

```bash
ruff check .
```

## CI/CD

Un pipeline GitHub Actions (`.github/workflows/ci.yml`) s'exécute automatiquement
à chaque `push` et `pull_request`. Il effectue :

1. **Linting** du code avec `ruff`.
2. **Tests unitaires** avec `pytest` / `pytest-django`.

La branche `main` est protégée : toute contribution doit passer par une
Pull Request validée par un pair et par la CI (lint + tests au vert) avant fusion.

## Contribution

1. Crée une branche depuis `main` : `git checkout -b feature/ma-fonctionnalite`
2. Commit tes changements : `git commit -m "Description claire"`
3. Push ta branche : `git push origin feature/ma-fonctionnalite`
4. Ouvre une Pull Request vers `main`.

## Licence

Ce projet est distribué sous licence MIT. Voir le fichier [LICENSE](LICENSE).