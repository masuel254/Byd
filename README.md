# Guide SEAL U DM-i

Application web installable (PWA) qui résume le manuel d'utilisation français du BYD SEAL U DM-i : clés, modes hybrides, recharge, aides à la conduite, voyants, entretien et pannes. Elle fonctionne hors connexion une fois installée.

Guide non officiel. En cas de doute, le manuel BYD fait foi.

## Adresse

https://masuel254.github.io/byd/ (GitHub Pages, branche `main`, dossier racine). Les mises à jour sont poussées directement dans ce dépôt.

## Installer sur le téléphone

- **iPhone** : ouvrez l'adresse dans Safari, touchez Partager, puis « Sur l'écran d'accueil ».
- **Android** : ouvrez l'adresse dans Chrome, menu ⋮, puis « Installer l'application ».

## Contenu

| Fichier | Rôle |
|---|---|
| `index.html` | L'application (contenu et interface) |
| `manifest.webmanifest` | Nom, icône et couleurs pour l'installation |
| `sw.js` | Fonctionnement hors connexion |
| `icon-192.png`, `icon-512.png`, `apple-touch-icon.png` | Icônes |
| `version.json` | Numéro de version, détection des mises à jour |
| `.nojekyll` | Demande à GitHub Pages de servir les fichiers tels quels |

À chaque mise à jour, `version.json` change de numéro et le cache de `sw.js` passe à la version suivante (`sealu-guide-vN`) : l'appli installée propose alors « Mettre à jour ».
