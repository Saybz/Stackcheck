# Direction technique — à confirmer après audit du dépôt

## Architecture précédemment envisagée
- Frontend : Next.js + TypeScript.
- Backend : NestJS REST.
- Types partagés : package dédié.
- Base de données : PostgreSQL.
- ORM envisagé : Prisma.
- UI : Tailwind + primitives accessibles (shadcn/Radix comme base possible, fortement personnalisées).
- Validation : choisir une approche cohérente (DTO/class-validator ou Zod) et éviter les doubles schémas divergents.
- Tests : Vitest/Jest selon architecture + Playwright.
- Déploiement : Docker Compose sur VPS.
- Worker/cron pour tâches RSS/IA si nécessaire ; Redis/BullMQ seulement si les besoins le justifient.

## Architecture antérieure du dépôt décrite par l'utilisateur
- `apps/web` : Next.js, port 3000.
- `apps/api` : NestJS, port 3001.
- `packages/shared-types`.
- PostgreSQL, MinIO, Redis envisagés ; Docker Compose prêt mais services pas encore intégrés dans le code au moment de la description.

## À faire avant toute implémentation
Inspecter l'état réel du dépôt et ses versions. Ne pas considérer les informations ci-dessus comme état actuel garanti.
- Identifier monorepo, gestionnaire de paquets, conventions, lint, tests.
- Vérifier Docker Compose et services réellement actifs.
- Cartographier modules, routes, schémas, composants.
- Détecter secrets/configuration.
- Proposer un plan d'évolution incrémental.
Ne pas ajouter MinIO ou Redis sans besoin concret. MinIO n'est pas nécessaire pour le MVP si le stockage local temporaire/sécurisé suffit.
