# MuscuMate

Carnet de musculation personnel, pensé pour l'iPhone : machines de la salle, programmes, séances, minuteur de repos, 1RM et progrès.

## Utiliser l'appli

1. Ouvre l'adresse GitHub Pages du dépôt dans Safari sur l'iPhone.
2. Touche **Partager › Sur l'écran d'accueil** : l'appli s'installe avec son icône et fonctionne hors ligne.

## Où sont les données ?

- Dans cette version, toutes les données restent **sur le téléphone** (stockage du navigateur). Rien n'est envoyé sur GitHub.
- Pense à faire un export de temps en temps : Profil (rond en haut à droite) › Réglages › Sauvegarde › Télécharger.
- Pour reprendre les données de la version Claude, exporte-les là-bas puis importe le fichier ici.

## Reconnaissance photo des machines

Hors de Claude, la reconnaissance photo utilise l'API Anthropic. Colle ta clé dans Réglages › Reconnaissance photo. La clé reste sur le téléphone et chaque analyse est facturée sur ton compte Anthropic.

## Contenu du dépôt

- `index.html` : toute l'appli (HTML, CSS et JavaScript, sans dépendance).
- `manifest.webmanifest`, `sw.js`, icônes : installation sur l'écran d'accueil et mode hors ligne.
