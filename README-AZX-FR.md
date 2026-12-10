# AZX WebKit Host — édition personnalisée

Cette archive est une personnalisation visuelle de **WebKitty** pour une utilisation locale sur PS4.

## Ce qui a été personnalisé
- Nom et identité visuelle : AZX WebKit Host.
- Palette par défaut noire et cyan.
- Libellés de l'écran d'accueil et de la page d'informations.
- Nom du projet dans les messages internes.

## Compatibilité et nexHEN
Le code source fourni contient déjà le choix nexHEN et le fichier
`includes/payloads/HEN/nexHEN-ps4.bin`. Le sélecteur existant choisit ce fichier
lorsque nexHEN est sélectionné. Le fichier fourni dans cette archive n'a pas été
remplacé par un autre binaire.

Le dépôt amont annonce la prise en charge du firmware 14.02 dans sa matrice de
compatibilité. Cela ne constitue pas un test de fonctionnement sur ta console.

## Utilisation
Héberge le dossier `WebKitty-main` sur un serveur HTTP local compatible, puis
ouvre son adresse depuis le navigateur PS4. Conserve l'arborescence complète :
les scripts, caches, manifestes, ressources et payloads doivent rester à leurs
emplacements relatifs.

## Crédits et licence
Moteur et projet d'origine : **WebKitty**, par ArabPixel.
Dépôt : https://github.com/ArabPixel/WebKitty

Les fichiers upstream et leurs mentions de copyright sont conservés.
Consulte `LICENSE` (AGPL-3.0-or-later) et `README.md` pour les conditions,
crédits et instructions officielles. Cette personnalisation ne revendique pas
la création du moteur d'exploitation.
