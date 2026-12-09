# Hands-on AI — M2

Ressources de cours sur l'apprentissage automatique pour la mécanique : présentations, notebooks et références.

## Contenu

| Dossier | Contenu |
|---|---|
| `presentations/` | Supports de présentation |
| `notebooks/` | Notebooks Jupyter exécutables |
| `ressources/` | Références bibliographiques et liens |

### Module PINN (Physics-Informed Neural Networks)

- **`presentations/PINN_Raissi2019_lecture_guidee.pptx`** — lecture guidée de Raissi, Perdikaris & Karniadakis (2019) : concepts, positionnement, points forts et points faibles. Chaque diapositive renvoie à la section, aux équations, aux figures et à la page du papier.
- **`notebooks/01_PINN_barre_traction_parametrique.ipynb`** — PINN paramétrique pour une barre en traction à section variable par morceaux : un réseau par morceau, entrées $(x, E_1, E_2, E_3)$, conditions d'interface dans la perte, validation contre la solution exacte, exercices.

## Installation

```bash
python -m venv .venv
source .venv/bin/activate        # Windows : .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

Le notebook de la barre s'exécute en quelques minutes sur CPU, sans GPU.

## Article de référence

Le PDF de l'article n'est pas inclus dans le dépôt (droits de l'éditeur). Voir `ressources/references.md`.
