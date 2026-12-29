# CalCount

Appli web qui calcule les doses de tes aliments selon ton objectif de calories du jour.

## Utilisation

Active GitHub Pages (Settings, Pages, branche `main`, dossier `/ (root)`), puis ouvre l'adresse sur ton téléphone.

- iPhone : Safari, Partager, « Sur l'écran d'accueil ».
- Android : Chrome, menu, « Ajouter à l'écran d'accueil » ou « Installer l'application ».

Après une première ouverture, l'appli marche aussi hors ligne.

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

`manifest.webmanifest`, `sw.js` et `icons/` servent à l'installation et au mode hors ligne. Le reste est dans `index.html` : la liste des aliments (`FOODS`), les limites de doses par type d'aliment (`CAT`) et le calcul (`solve` et `compute`).
