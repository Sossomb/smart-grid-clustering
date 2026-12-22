# Smart Grid : profils de consommation électrique de foyers londoniens

Projet de groupe (M1 Data Science & IA, ISI) : regrouper des foyers selon la **forme** de leur courbe de charge, par apprentissage non supervisé.

**Équipe :** Alpha Mamadou Douah BARRY, Khalilou Yacouba TANDIA, Ndeye Sophie MBAYE, Issiaka TRAORE

## Données

[Smart meters in London](https://www.kaggle.com/datasets/jeanmidev/smart-meters-in-london) (Kaggle) : 5 560 foyers exploités, de novembre 2011 à février 2014, une mesure toutes les 30 minutes. Les données ne sont pas incluses dans le dépôt.

Clustering réalisé sur janvier 2013, avec les seuls foyers ayant 31 jours complets (4 708).

## Démarche

1. **Analyse exploratoire** : qualité des données, courbes de charge, météo, calendrier, catégories ACORN.
2. **Approche A, séries temporelles** (800 foyers) : K-means DTW, CAH sur distances DTW, K-Shape.
3. **Approche B, 48 variables** (4 705 foyers, normalisés par ligne) : K-means, CAH, GMM, DBSCAN, ACP.
4. **Évaluation** : silhouette, Davies-Bouldin, ARI, stabilité entre janvier et février, tests du χ².

## Résultats

### Deux profils (K-means, approche B)

| Profil | Foyers | Ratio jour/nuit | Heure de pointe | kWh/jour |
|---|---|---|---|---|
| Jour actif | 2 704 (57 %) | 2,09 | 18 h 30 | 12,5 |
| Nocturne / consommation continue | 2 001 (43 %) | 1,13 | 19 h 30 | 12,9 |

K-means DTW (approche A) fait ressortir deux profils de formes proches.

### Qualité et robustesse

| Critère | Approche A (K-means DTW) | Approche B (K-means) |
|---|---|---|
| Silhouette | 0,266 | 0,143 |
| Stabilité janvier / février (ARI) | 0,626 | 0,575 |

Les deux silhouettes utilisent des distances différentes et ne se comparent pas directement.

### Croisements

- **Météo (EDA, toute la période)** : 50,5 % des foyers ont une corrélation consommation/température inférieure à -0,3.
- **ACORN** : lien significatif mais faible en approche B (p = 0,003), non significatif en approche A (p = 0,82).
- **Tarif dynamique** : aucun lien significatif avec les profils.

## Limites

- Les clusters se chevauchent (silhouettes faibles).
- Les méthodes convergent peu : ARI de 0,42 entre K-means et CAH, 0,04 entre K-means et GMM, et de 0,01 à 0,04 entre les méthodes de l'approche A.
- La typologie est donc une première segmentation, à confirmer sur d'autres saisons.

## Reproduire

1. Installer les dépendances : `pip install -r requirements.txt`
2. Télécharger les données Kaggle dans `notebooks/data/`.
3. Exécuter `eda_smart_grid.ipynb`, `ApprocheA.ipynb` puis `ApprocheB.ipynb`.
