# ClientFlow

CRM SaaS pour indépendants, freelances et petites entreprises (React + Express + PostgreSQL + Prisma).

## Lancer le projet (Windows / PowerShell)

Prérequis : Node.js 20+, PostgreSQL (ou Docker), VS Code.

```powershell
# 1. Base de données (au choix)
#    a) Docker :  docker compose up -d
#    b) PostgreSQL installé : créer une base "clientflow"

# 2. Configuration du serveur
cd server
Copy-Item .env.example .env      # puis ajuster DATABASE_URL et JWT_SECRET
npm install
npx prisma migrate dev --name init
cd ..

# 3. Client
cd client
npm install
cd ..

# 4. Démarrage (deux terminaux, ou un seul avec la racine)
cd server ; npm run dev          # API sur http://localhost:4000
cd client ; npm run dev          # Application sur http://localhost:5173
```

Option : à la racine, `npm install` puis `npm run dev` lance l'API et le client ensemble.

Ouvrir http://localhost:5173, créer un compte, et c'est parti.

## Structure
- `server/` : API Express + Prisma (routes dans `src/routes`, alertes dans `src/services`)
- `client/` : application React (pages dans `src/pages`, tableau générique dans `src/components/ResourcePage.tsx`)

## Production
- Serveur : `npm run build` puis `npx prisma migrate deploy` et `npm start` (variables `.env` à définir).
- Client : `npm run build`, avec `VITE_API_URL` pointant vers l'API (ex. `https://api.mondomaine.com/api`) et `CLIENT_URL` côté serveur pour le CORS.
