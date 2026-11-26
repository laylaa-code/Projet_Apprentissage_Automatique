# Mini-projet — Apprentissage automatique

## 1. Présentation du projet

Ce mini-projet a pour objectif d'étudier le décrochage et la réussite des étudiants en appliquant différentes méthodes d'apprentissage automatique étudiées en cours.

La base de données utilisée provient de l'UCI Machine Learning Repository. Elle contient 4 424 étudiants, 36 caractéristiques et trois classes :

- **Dropout** : étudiant ayant abandonné ses études.
- **Enrolled** : étudiant encore inscrit.
- **Graduate** : étudiant diplômé.

## 2. Travail réalisé

Le projet est organisé en trois parties :

### Partie 1 : Arbre de décision

Implémentation d'un arbre de décision avec NumPy et Pandas, sans utiliser l'arbre de scikit-learn, afin de sélectionner les huit caractéristiques les plus importantes.

### Partie 2 : Régression logistique et SVM

Entraînement des deux modèles sur les caractéristiques sélectionnées, puis comparaison de leurs performances à l'aide du F1-score, des matrices de confusion et des courbes ROC.

### Partie 3 : K-means

Regroupement des étudiants selon leurs caractéristiques, choix du nombre de clusters à l'aide du score de silhouette et analyse des profils obtenus.

## 3. Structure du projet

- `data.csv` : base de données utilisée.
- `Projet_Decrochage_Etudiants.ipynb` : notebook contenant le code, les explications et les résultats.
- `generer_rapport.py` : script de génération du rapport.
- `Rapport_Mini_Projet_Final_Couverture_Pro.docx` : rapport final du mini-projet.
- `requirements.txt` : bibliothèques nécessaires à l'exécution.
- `README.md` : présentation du projet.
- `figures/` : dossier contenant les graphiques générés.

## 4. Bibliothèques utilisées

- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Python-docx

## 5. Exécution du projet

Ouvrir le dossier du projet dans VS Code et installer les bibliothèques nécessaires avec la commande suivante :

```powershell
py -3.11 -m pip install -r requirements.txt
```

Ouvrir ensuite le fichier `Projet_Decrochage_Etudiants.ipynb`, sélectionner l'environnement Python 3.11 et cliquer sur **Run All**.

Les résultats sont affichés dans le notebook et les graphiques sont enregistrés dans le dossier `figures`.

## 6. Résultats obtenus

| Modèle | F1-score macro |
|---|---:|
| Régression logistique | 0,688 |
| SVM (RBF) | 0,714 |

Le SVM donne des résultats légèrement meilleurs que la régression logistique.

Pour K-means, le meilleur nombre de clusters obtenu est de 3, avec un score de silhouette d'environ 0,274. Le cluster 1 présente la proportion de décrocheurs la plus élevée, avec 76,3 %.

## 7. Conclusion

Ce mini-projet nous a permis d'appliquer les méthodes étudiées en cours, de sélectionner les caractéristiques importantes, de comparer deux modèles de classification et d'identifier différents profils d'étudiants.

## 8. Source des données

UCI Machine Learning Repository — Predict Students' Dropout and Academic Success.

https://archive.ics.uci.edu/dataset/697/predict+students+dropout+and+academic+success