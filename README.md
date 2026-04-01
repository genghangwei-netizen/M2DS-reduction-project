# ICA et Optimisation Stochastique

Ce dépôt contient :
- le rapport final (`reduction_project_Geng_Hangwei.pdf`)
- le notebook principal (`reduction—project_Geng.ipynb`)

## Reproduction des résultats

Pour reproduire les résultats du rapport :

1. ouvrir le notebook `reduction—project_Geng.ipynb` ;
2. exécuter toutes les cellules dans l’ordre (`Run all`) ;
3. le notebook régénère :
   - les résultats ICA sur données synthétiques ;
   - les résultats LiNGAM sur données synthétiques ;
   - les expériences selon la taille d’échantillon et la dimension ;
   - l’analyse exploratoire sur données réelles.

## Paramètres de reproductibilité

Les principales graines aléatoires sont fixées directement dans le code afin d’assurer la reproductibilité des expériences.

Les hyperparamètres des différentes méthodes sont également définis explicitement dans le notebook, en particulier pour :
- FastICA
- Infomax batch
- SGD-ICA
- Adam-ICA
- ICA à gradient naturel

Pour les expériences LiNGAM sur données réelles, les paramètres de bootstrap, les seuils et les graines aléatoires sont également fixés dans le notebook.
