# Trame Studio

Application web statique installable (PWA), prête à être publiée sur GitHub Pages. Le traitement des images se fait dans le navigateur : les photos ne sont pas envoyées au dépôt ni à un serveur.

## Modes disponibles

- **Trame** : peins la bande où tu veux voir les points, puis ajuste la taille, l’espacement et les tons. Les points restent dans cette zone, avec des reflets qui reprennent la lumière de la photo. Utilise la gomme pour corriger le masque.
- **Couleur +** : applique #BBFF00 sur les hautes lumières selon un seuil et une transition réglables, comme le mode « Couleur plus foncée » décrit.
- **Gommettes** : 3 ou 4 gommettes PNG vert citron texturées comme du papier, dispersées sans grille et parfois avec un coin plié. Taille et écartement réglables. Le fichier `gommette.png` est l’asset transparent utilisé dans l’app.

## Publier sur GitHub Pages

1. Crée un dépôt GitHub pour l’application.
2. Ajoute le contenu de ce dossier à la racine du dépôt et pousse la branche `main`.
3. Dans **Settings → Pages**, sélectionne **GitHub Actions** comme source si ce n’est pas déjà fait.
4. Le workflow `.github/workflows/pages.yml` publie le site. L’adresse sera de la forme `https://TON-COMPTE.github.io/NOM-DU-DEPOT/`.

Le dépôt et le site Pages sont publics avec GitHub Free. Ne mets aucune image personnelle dans ce dépôt : l’application n’en a pas besoin.

## Ajouter sur l’écran d’accueil

- **iPhone** : ouvre l’adresse publiée dans Safari, touche **Partager**, puis **Sur l’écran d’accueil** → **Ajouter**.
- **Android** : ouvre l’adresse dans Chrome, puis le menu ⋮ → **Installer l’application** ou **Ajouter à l’écran d’accueil**.

Le service worker conserve les fichiers de l’application pour permettre de la relancer hors connexion après le premier chargement. Les photos à traiter doivent être choisies de nouveau après fermeture de la page.
