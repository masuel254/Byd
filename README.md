# Guide SEAL U DM-i

Application web installable (PWA) qui résume le manuel d'utilisation français du BYD SEAL U DM-i : clés, modes hybrides, recharge, aides à la conduite, voyants, entretien et pannes. Elle fonctionne hors connexion une fois installée.

Guide non officiel. En cas de doute, le manuel BYD fait foi.

## Mise en ligne avec GitHub Pages

1. Créez un dépôt public sur GitHub, par exemple `sealu-guide`.
2. Envoyez tous les fichiers de ce dossier à la racine du dépôt (bouton **Add file → Upload files**).
3. Allez dans **Settings → Pages**. Dans « Build and deployment », choisissez **Deploy from a branch**, branche `main`, dossier `/ (root)`, puis enregistrez.
4. Au bout d'une à deux minutes, l'appli est en ligne à l'adresse `https://VOTRE-PSEUDO.github.io/sealu-guide/`.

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
| `.nojekyll` | Demande à GitHub Pages de servir les fichiers tels quels |

Après une modification de `index.html`, changez le numéro de version dans `sw.js` (`sealu-guide-v1` → `v2`) pour que les téléphones récupèrent la nouvelle version.
