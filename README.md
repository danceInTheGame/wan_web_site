# Site promotionnel Wan

Page web statique et autonome (HTML, CSS et JavaScript, sans framework) destinée à promouvoir l’application Wan.

## Aperçu local

À la racine du dépôt :

```bash
python3 -m http.server 8000
```

Puis ouvrir <http://localhost:8000>.

## Lien de téléchargement

Tous les boutons « Télécharger » utilisent le lien de téléchargement défini dans `index.html`. Pour le remplacer, cherchez les URLs contenant `1PbxR7FkJ0LADjynhWpR8va2Gig2Hc0RN` et remplacez-les par la nouvelle adresse.

## Publier sur GitHub Pages

Le workflow `.github/workflows/pages.yml` publie la racine du dépôt lorsqu’elle est poussée sur `main`, ou à la demande depuis l’onglet **Actions**.

Activation unique requise dans le dépôt GitHub : **Settings → Pages → Build and deployment → Source : GitHub Actions**, puis relancer le workflow **Publish Wan website**.

Le site peut aussi être déployé tel quel sur Netlify, Vercel, Cloudflare Pages ou tout hébergeur statique, avec la racine du dépôt comme dossier publié.

## Contenu

- `index.html` — page promotionnelle complète
- `styles.css` — design, animations et responsive
- `script.js` — menu mobile, apparitions, compteurs, accordéon FAQ, inclinaison de la maquette TV, zapping animé avec numéro de chaîne, animation « scan du QR code → TV/PC », barre de progression, lien actif et projecteur sur les cartes (tout est désactivé si l’utilisateur préfère réduire les animations)
- `assets/wan_logo.png` — logo Wan

Les photographies d’illustration proviennent d’Unsplash.
