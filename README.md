BRIGHTS STUDIO — Site vitrine minimal

Site statique (HTML/CSS/JS) avec:
- En‑tête minimal (réseaux à gauche, marque au centre, icônes à droite)
- Hero épuré (ARTISTE BRIGHT — l’art qui vous ressemble)
- Carrousel pleine largeur sous le hero
- Sections ABOUT et NEW ARRIVALS

Démarrer en local (éviter CORS)
- Python (recommandé):
  python3 -m http.server 8000
  Ouvrez: http://localhost:8000/brightslights.html
- Node (si vous avez npm):
  npx serve .

Exporter sur GitHub
1) Créez un dépôt GitHub (ex: brights-studio), sans README/LICENCE.
2) Dans ce dossier:
  git init
  git branch -M main
  git add .
  git commit -m "feat: initial BRIGHTS STUDIO site"
  git remote add origin https://github.com/<votre-user>/<votre-repo>.git
  git push -u origin main

Si Git demande un mot de passe, utilisez un Personal Access Token (PAT) GitHub.

Déployer sur GitHub Pages (optionnel)
- Réglages du dépôt → Pages → Source: Deploy from a branch, branch main, dossier /root
- URL: https://<votre-user>.github.io/<votre-repo>/brightslights.html

Arborescence
- brightslights.html — page principale
- image/ — images et vidéos

Personnalisation
- Remplacez les liens sociaux dans l’en‑tête.
- Mettez votre police (.woff2 ou URL d’intégration) si vous souhaitez coller à la référence.
- Ajustez la hauteur du carrousel via --carousel-h et la largeur via --container dans :root.
# bright-studiov2
# bright-studiov2
# bright-studiov2
# bright-studiov2
# bright-studiov2
