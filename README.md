# Les Épreuves du Soir

Application web (PWA) pour iPhone et iPad : des missions du soir à faire avec son enfant, d'abord pour se défouler, puis pour s'apaiser avant le coucher. On compose la mission par tirage au sort ou épreuve par épreuve. Chaque épreuve a une illustration, une fiche « Pour papa » (étapes, matériel, sécurité, pourquoi ça aide) et un chrono. L'appli marche hors ligne.

Aucun historique n'est conservé. L'appareil garde seulement les réglages (prénom, époque, durée, filtres) et les programmes enregistrés.

## Installation sur iPhone / iPad

1. Ouvrir l'adresse GitHub Pages du dépôt dans **Safari**.
2. Toucher **Partager**, puis **Sur l'écran d'accueil**.
3. Lancer l'application depuis l'icône : elle s'ouvre en plein écran et marche hors ligne.

## Hébergement (GitHub Pages)

Le workflow `.github/workflows/pages.yml` publie la branche `main` à chaque push. À faire une seule fois : **Settings → Pages → Source : GitHub Actions**. Sur un dépôt privé, GitHub Pages demande un abonnement GitHub Pro ; sinon, rendre le dépôt public.

## En local

```bash
python3 -m http.server 8080   # puis http://localhost:8080
```

## Fichiers

```
index.html            toute l'application (styles, illustrations SVG, logique)
manifest.webmanifest  nom, icônes, affichage plein écran
sw.js                 cache hors ligne (incrémenter VERSION à chaque modification)
fonts/                Cinzel et Andika (woff2, servies localement)
icons/                icône d'écran d'accueil (180, 192, 512, maskable)
keepawake.mp4         vidéo muette qui garde l'écran allumé sur les iOS sans Wake Lock
```
