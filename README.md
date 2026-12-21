# Portfolio Admin

Dashboard d'administration React pour le portfolio de Koffi Lévis AKALETE.

## Fonctionnalités

- **Tableau de bord** : statistiques, messages récents, accès rapides
- **Contenu** : édition bilingue (FR/EN) de toutes les sections
  - Profil (identité, liens sociaux, avatar, CV)
  - Compétences, Projets, Services, Certifications
  - Parcours, Méthode, Soft skills
  - Textes UI, JSON brut
- **Messages** : boîte de réception, statuts (nouveau, lu, archivé)
- **Paramètres** : titre du site, langue par défaut, session

## Configuration

Variables d'environnement :
- `VITE_API_URL` — URL de l'API (ex: `https://akaletekoffilevis.doasp.net`)
- `VITE_PUBLIC_SITE_URL` — URL du site public (ex: `https://akaletekoffilevis.vercel.app`)

## Développement local

```bash
npm install
npm run dev          # http://localhost:5174
```

## Build & déploiement

```bash
npm run build        # tsc + vite build → dist/
```

Déployé sur Vercel (build: `npm run build`, output: `dist`).

## Licence

© 2026 Koffi Lévis AKALETE. Tous droits réservés.
EOF