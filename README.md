# Site promotionnel Wan

Page web statique et autonome (HTML, CSS et JavaScript, sans framework) destinée à promouvoir l’application Wan.

## Aperçu local

Depuis le dossier `website/` :

```bash
python3 -m http.server 8000
```

Puis ouvrir <http://localhost:8000>.

## Lien de téléchargement

Tous les boutons « Télécharger » pointent vers `https://danceinthegame.github.io/wan_web_site/wan.apk` : l’APK est déposé à la racine du dépôt `wan_web_site` (GitHub Pages), le téléchargement démarre donc directement, sans page intermédiaire ni choix de compte. Pour publier une nouvelle version, remplacez `wan.apk` dans ce dépôt (le fichier doit rester sous 100 Mo, limite de GitHub).

## Publier sur GitHub Pages

Le workflow `.github/workflows/website-pages.yml` (à la racine du dépôt) publie uniquement le dossier `website/` lorsqu’il est poussé sur `main`, ou à la demande depuis l’onglet **Actions**.

Prérequis dans le dépôt GitHub : **Settings → Pages → Build and deployment → Source : GitHub Actions**.

Le site peut aussi être déployé tel quel sur Netlify, Vercel, Cloudflare Pages ou tout hébergeur statique, avec `website/` comme dossier racine.

## Contenu

- `index.html` — page promotionnelle complète
- `styles.css` — design, animations et responsive
- `script.js` — menu mobile, apparitions, compteurs, accordéon FAQ, inclinaison de la maquette TV, zapping animé avec numéro de chaîne, animation « scan du QR code → TV/PC », barre de progression, lien actif et projecteur sur les cartes (tout est désactivé si l’utilisateur préfère réduire les animations)
- `assets/wan_logo.png` — logo Wan

Les photographies d’illustration proviennent d’Unsplash.
