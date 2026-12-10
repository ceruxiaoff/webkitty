# Publier AZX WebKit Host avec GitHub Pages

1. Crée un dépôt GitHub nommé `azx-webkit-host`.
2. Pour une publication gratuite sur GitHub Pages, rends le dépôt public si ton offre l'exige.
3. Décompresse cette archive et téléverse **tout le contenu** du dossier `WebKitty-main` à la racine du dépôt.
   Le fichier `index.html` doit être directement à la racine du dépôt, pas dans un sous-dossier supplémentaire.
4. Dans GitHub, ouvre **Settings → Pages**.
5. Dans **Build and deployment**, choisis **Deploy from a branch**.
6. Sélectionne la branche `main` et le dossier `/ (root)`, puis clique sur **Save**.
7. Attends la fin du déploiement. GitHub affichera l'adresse de ton site dans **Settings → Pages**.

Conserve toute l'arborescence et tous les fichiers. Ne téléverse pas seulement `index.html`.

## À savoir
- Le fichier `CNAME` de l'hébergement WebKitty d'origine a été retiré pour éviter de rediriger le projet vers le domaine d'un tiers.
- Le fichier `.nojekyll` est inclus.
- Cette archive est une personnalisation du projet WebKitty ; elle ne constitue pas une validation du fonctionnement sur une console réelle.
- Respecte la licence AGPL-3.0-or-later et les crédits du projet WebKitty.
