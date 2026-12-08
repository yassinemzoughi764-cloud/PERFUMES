# Maison Ambre — boutique de parfums (Node.js + SQLite)

## Démarrer
1. Installer Node.js 20.6 ou plus récent.
2. `cp .env.example .env` puis modifier JWT_SECRET, ADMIN_EMAIL et ADMIN_PASSWORD.
3. `npm install` puis `npm start`.
4. Boutique : http://localhost:3000 — Administration : http://localhost:3000/admin.html (connectez-vous avec le compte admin du .env).

## Structure
- `server.js` : démarre le serveur.
- `src/db.js` : tables SQLite (`data.db`) et produits d’exemple. Modifiez la liste des parfums ici avant le premier démarrage, ou via la page admin.
- `src/auth.js` : connexion par cookie sécurisé (JWT) et protection des routes.
- `src/routes.js` : API (comptes, produits, commandes).
- `public/` : le site (index.html, shop.js, style.css) et l’admin (admin.html, admin.js).

## Mise en ligne
Hébergez-le sur un service qui exécute Node.js avec un disque persistant (Render, Railway, Fly.io, un VPS). Définissez `NODE_ENV=production` et les variables du `.env` sur l’hébergeur, et servez-le en HTTPS.
