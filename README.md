# Fine-tuning LoRA de Qwen2.5-1.5B-Instruct

## Objectif

À partir d’une description de tâche en texte libre, le modèle produit un objet JSON :

    {"categorie": "bug", "priorite": "haute", "bloquant": true}

- categorie : developpement, bug, reunion, redaction, analyse_donnees, administratif, support_client, autre
- priorite : haute, moyenne, basse
- bloquant : true ou false

## Contenu

- finetuning_classification_qwen.ipynb : tout le pipeline
- train.jsonl : 24 exemples d’entraînement
- val.jsonl : 7 exemples d’évaluation
- requirements.txt : dépendances

## Exécution sur Google Colab

1. Importer le notebook, puis choisir le GPU T4 (Exécution, Modifier le type d’exécution).
2. Déposer train.jsonl et val.jsonl dans le panneau Fichiers.
3. Exécuter toutes les cellules.
4. Télécharger les dossiers adaptateur et modele_fusionne avant de fermer la session.

## Exécution en local

    python -m venv .venv
    source .venv/bin/activate        (Windows : .venv\Scripts\activate)
    pip install -r requirements.txt
    jupyter notebook finetuning_classification_qwen.ipynb

Un GPU est recommandé. Le premier lancement télécharge le modèle (quelques Go).

## Étapes

1. Évaluation du modèle de base sur val.jsonl.
2. Entraînement de l’adaptateur LoRA (r=16, alpha=32, 5 epochs).
3. Sauvegarde, puis rechargement avec le modèle de base.
4. Évaluation avec les mêmes critères et comparaison.
5. Fusion, sauvegarde et vérification du modèle fusionné.

## Fichiers générés

- adaptateur/ : adaptateur LoRA
- modele_fusionne/ : modèle autonome
- checkpoints/ : dossier de travail de l’entraînement

## Limites

- Jeu de données très petit : un exemple de validation pèse environ 14 points.
- Seulement 4 exemples d’entraînement sur 24 sont bloquants.
