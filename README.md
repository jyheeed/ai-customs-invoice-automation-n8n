# Automatisation de la préparation des titres de commerce extérieur

Prototype d'automatisation visant à préparer les lignes d'un titre de commerce extérieur à partir de factures fournisseurs au format PDF. Le projet combine un workflow n8n, la lecture de documents, l'extraction assistée par IA, un référentiel de nomenclatures et des règles déterministes de calcul.

> **Limite importante :** il s'agit d'un outil d'aide à la préparation. Les quantités, codes et montants doivent être vérifiés par une personne qualifiée avant toute utilisation douanière.

## Contenu du projet

- `Douane data_NGP\Code NGP dataset.ipynb` : collecte et nettoyage des nomenclatures NGP publiées sur ddouane.com.
- `Douane data_NGP\ddouane_nomenclatures.csv` et `.xlsx` : fichiers de nomenclature générés par le notebook.
- `Douane data_NGP\requirements.txt` : dépendances Python.
- `n8n_code.json` : export local du workflow n8n. Il est exclu de Git jusqu'à vérification et suppression des identifiants et références propres à l'espace n8n.
- `Rapport_stage\` : rapport de stage, exclu de Git par défaut car il peut contenir des informations métier à valider avant partage.

Les factures fournisseurs et le référentiel client ne sont pas nécessaires pour exécuter le notebook et sont volontairement exclus du dépôt.

## Prérequis

- Python 3.10 ou plus récent
- Visual Studio Code avec l'extension Jupyter, ou Jupyter Notebook
- Accès Internet pour récupérer les nomenclatures depuis ddouane.com
- Une instance n8n et les comptes/API nécessaires pour configurer et exécuter le workflow (les credentials ne sont pas fournis)

## Installation du notebook

Depuis la racine du projet, dans PowerShell :

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r ".\Douane data_NGP\requirements.txt"
```

Ouvrir ensuite `Douane data_NGP\Code NGP dataset.ipynb` dans VS Code, sélectionner l'environnement `.venv` comme noyau Python et exécuter les cellules. Le notebook génère les fichiers CSV et Excel définis dans ses constantes de configuration. L'exécution interroge le site ddouane.com et peut devoir être adaptée si sa structure change.

## Workflow n8n

L'export `n8n_code.json` présent dans l'espace de travail n'est pas inclus dans le dépôt par défaut : il contient des identifiants de credentials, des identifiants de webhook et des références à des services externes. Avant tout partage, créer un export nettoyé, vérifier qu'il ne contient aucun secret ni donnée client, puis configurer les credentials directement dans n8n.

Le workflow orchestre le dépôt des factures, leur lecture/OCR, l'extraction des articles, leur rapprochement avec un référentiel NGP, puis l'agrégation des données utiles au titre. Les services externes, modèles et comptes doivent être configurés dans l'instance n8n utilisée.

## Données et confidentialité

Le `.gitignore` exclut les factures, les fichiers de classification propres au client, le rapport de stage et l'export n8n non nettoyé. Ne pas retirer ces exclusions avant d'avoir vérifié les droits de partage et l'absence de données confidentielles. Les nomenclatures douanières générées restent présentes dans le projet.

## Évaluation

Les résultats et limites sont détaillés dans le rapport de stage local. Ils montrent notamment que la classification et les montants agrégés ne suffisent pas à garantir l'exactitude de toutes les quantités. Une validation humaine reste indispensable.
