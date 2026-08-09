# 🎲 Jeu des Dés

Jeu de dés pour couples, en application web mobile autonome (PWA). Aucune dépendance, aucun serveur, aucune donnée envoyée : tout tourne dans le navigateur et les réglages restent sur l'appareil.

## Contenu

```
index.html                  Le jeu (HTML + CSS + JS, un seul fichier)
manifest.json               Métadonnées PWA (nom, icônes, couleurs)
sw.js                       Service worker — fonctionnement hors ligne
.nojekyll                   Empêche GitHub Pages de filtrer les fichiers
icons/                      Icônes 192 / 512 / maskable / Apple
```

## Fonctionnalités

- Deux dés 3D animés — Zone et Action, avec face Joker
- Trois niveaux d'intensité : **Doux**, **Moyen**, **Intense**
- Éditeur de faces : personnalisez les 5 zones et 5 actions de chaque niveau (sauvegardé localement)
- Vibration au lancer, sons de dés et carillon de résultat
- Secouer le téléphone pour lancer (activable dans les réglages)
- Installable sur l'écran d'accueil et jouable hors connexion

## Déploiement sur GitHub Pages

### Option A — via l'interface web (le plus simple)

1. Sur [github.com](https://github.com), cliquez **New repository**.
   - Nom : `jeu-des-des` (ou ce que vous voulez)
   - Visibilité : **Private** si vous ne souhaitez pas que ce soit public.
     ⚠️ GitHub Pages sur dépôt privé nécessite un plan payant. Pour un dépôt gratuit, choisissez **Public** — l'URL reste non indexée si vous ne la partagez pas, mais elle est techniquement accessible.
   - Ne cochez pas « Add a README ».
2. Sur la page du dépôt vide : **uploading an existing file**.
3. Glissez-déposez **tout le contenu de ce dossier**, dossier `icons/` inclus.
   (Si le glisser-déposer d'un dossier ne fonctionne pas, uploadez d'abord les fichiers racine, puis créez `icons/` en uploadant les 4 PNG.)
4. **Commit changes**.
5. Onglet **Settings** → **Pages** (menu de gauche).
6. Sous *Build and deployment* → *Source* : **Deploy from a branch**.
   Branch : `main`, dossier `/ (root)` → **Save**.
7. Attendez 1 à 2 minutes, puis rechargez la page : l'URL apparaît en haut.

   ```
   https://<votre-pseudo>.github.io/jeu-des-des/
   ```

### Option B — en ligne de commande

```bash
cd jeu-des-des
git init
git add .
git commit -m "Jeu des Dés — PWA"
git branch -M main
git remote add origin https://github.com/<votre-pseudo>/jeu-des-des.git
git push -u origin main
```

Puis activez Pages dans **Settings → Pages** (étapes 5-7 ci-dessus).

## Installer sur le téléphone

- **Android / Chrome** : ouvrez l'URL → menu ⋮ → *Ajouter à l'écran d'accueil*. Un bouton « 📲 Installer l'application » apparaît aussi directement dans le jeu.
- **iPhone / Safari** : ouvrez l'URL → bouton Partager → *Sur l'écran d'accueil*.

Une fois installée, l'application se lance en plein écran, sans barre d'adresse, et fonctionne sans connexion.

> Sur iOS, l'option « Secouer pour lancer » demande une autorisation d'accès aux capteurs de mouvement : activez-la dans les réglages ⚙️ du jeu et acceptez la demande.

## Mettre à jour le jeu

Après un nouveau `git push`, le service worker sert d'abord la version en cache. Pour forcer la mise à jour côté joueur, incrémentez la version du cache dans `sw.js` :

```js
const CACHE = 'jeu-des-des-v2';   // v1 → v2
```

## Test en local

Ouvrir `index.html` directement fonctionne pour le jeu, mais pas pour le service worker (il exige `http://` ou `https://`) :

```bash
cd jeu-des-des
python3 -m http.server 8000
# puis ouvrir http://localhost:8000
```

## Vie privée

Aucun réseau, aucun tracker, aucune analytique. Les niveaux, faces personnalisées et préférences sont stockés uniquement dans le `localStorage` du navigateur. Pour tout effacer : réglages du navigateur → données du site.
