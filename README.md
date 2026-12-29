# CalCount

Appli web qui calcule les doses de tes aliments selon ton objectif de calories du jour.

## Utilisation

Ouvre `index.html` dans un navigateur. Il n'y a rien à installer.

1. Règle ton objectif de calories en haut de la page.
2. Repas déjà pris : choisis « Déjà mangé », ajoute les aliments et leurs grammes.
3. Repas à venir : choisis « Calcule mes doses » et ajoute les aliments, les grammes sont calculés.
4. Ajuste avec + et −. La dose modifiée reste fixée et les autres s'adaptent.

## À savoir

- Hors de Claude, les données restent dans le navigateur (localStorage), sans synchronisation entre appareils.
- Le bouton « Estimer les valeurs avec Claude » n'apparaît que dans la version ouverte dans Claude.
- Les valeurs des aliments sont des moyennes approximatives. L'étiquette du produit est plus précise.
- L'objectif ne descend pas sous 1 200 kcal.

## Code

Tout est dans `index.html` : la liste des aliments (`FOODS`), les limites de doses par type d'aliment (`CAT`) et le calcul (`solve` et `compute`).
