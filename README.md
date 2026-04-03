# Segmentation de Dépôts GitHub — Analyse par Clustering

> Clustering non supervisé de 1 500 dépôts GitHub pour identifier les typologies de projets dans l'écosystème open-source.

**Auteure :** FEZEU BOUODA Sabrina Audrey

## Présentation

Ce projet applique trois algorithmes de clustering pour segmenter des dépôts GitHub selon des critères de popularité, d'activité et de maturité technique. L'objectif est de déterminer si l'écosystème se résume à une opposition "petits vs grands projets", ou s'il existe des catégories intermédiaires.

**Résultat final :** 3 segments distincts identifiés — projets standards, projets populaires/maintenus, et dépôts "superstars".

---

## Jeu de données

| Variable | Description |
|---|---|
| `star`, `fork`, `watch` | Indicateurs de popularité |
| `issue`, `pull_requests` | Indicateurs d'activité |
| `commits`, `branches`, `contributers` | Indicateurs de maturité technique |

1 500 dépôts GitHub issus de plusieurs thématiques (Data Science, Web, DevOps...).

---

## Méthodologie

### Pipeline de prétraitement
- **Parsing** — conversion regex des formats chaîne (`47.9k` → `47900`)
- **Valeurs manquantes** — imputation par la médiane (robuste aux distributions asymétriques)
- **Outliers** — conservés intentionnellement (ils représentent les projets "Superstar" que l'on cherche à identifier)
- **Transformation logarithmique** — `log1p` appliqué pour compresser les distributions à longue queue
- **Standardisation** — `StandardScaler` pour normaliser les features
- **ACP** — réduction de dimensionnalité pour la visualisation (67,7 % de variance expliquée)

### Algorithmes testés

| Algorithme | Résultat |
|---|---|
| **DBSCAN** | Rejeté — 80 à 95 % de bruit ou cluster unique trivial (densité inégale) |
| **K-Means (k=3)** | Méthode principale — 3 segments clairs, couverture totale |
| **Hiérarchique (Ward)** | Validation — confirme la structure obtenue par K-Means |

### Choix du k optimal
La méthode du coude et le score de silhouette convergent tous les deux vers **k=3** (silhouette ≈ 0,37).

---

## Résultats

| Cluster | Taille | Profil |
|---|---|---|
| **0 — Standard** | 62,2 % | Faible popularité et activité — dépôts typiques |
| **1 — Populaire** | 37,5 % | Visibilité et activité de contribution supérieures à la moyenne |
| **2 — Superstar** | 0,3 % | Valeurs extrêmes sur tous les indicateurs — grands projets open-source |

---

## Structure du projet

```
github-clustering/
├── Cluster_GitHub_Corrige.ipynb   # Notebook principal (corrigé, exécutable de bout en bout)
├── Github_data.csv                # Jeu de données
├── requirements.txt               # Dépendances Python
├── .gitignore
└── README.md
```

---

## Comment exécuter le projet

**1. Cloner le dépôt**
```bash
git clone https://github.com/VOTRE-USERNAME/github-clustering.git
cd github-clustering
```

**2. Installer les dépendances**
```bash
pip install -r requirements.txt
```

**3. Ouvrir le notebook**
```bash
jupyter notebook Cluster_GitHub_Corrige.ipynb
```

**4. Lancer toutes les cellules**
- Vérifier que `Github_data.csv` est bien dans le même dossier que le notebook
- Exécuter toutes les cellules du début à la fin (Noyau → Redémarrer et tout exécuter)

---

## Dépendances

```
pandas
numpy
matplotlib
seaborn
scikit-learn
scipy
```

Python 3.8+


## Conclusions principales

- DBSCAN est structurellement inadapté à ce jeu de données en raison de sa distribution à densité inégale
- K-Means et le clustering hiérarchique produisent une segmentation pyramidale cohérente
- L'écosystème open-source est très déséquilibré : une infime élite de projets "superstars" domine les métriques, tandis que la grande majorité des dépôts reste peu visible
- La segmentation est pilotée non seulement par la popularité, mais aussi par la **maturité technique** (commits, contributeurs)


## Perspectives

- Sous-segmenter le cluster "Superstar" pour distinguer les projets portés par une communauté de ceux soutenus par de grandes entreprises (GAFAM)
- Enrichir le jeu de données avec des variables supplémentaires (langage de programmation, ancienneté du dépôt, type de licence)
- Appliquer la segmentation pour recommander des projets similaires aux contributeurs
