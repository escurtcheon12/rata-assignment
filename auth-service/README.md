# Auth Service

GraphQL authentication service (NestJS + Prisma + Postgres + Redis).

## Endpoints

- GraphQL Playground: `http://localhost:3001/graphql`

## Environment Variables

This service expects:

- `PORT` (default `3001`)
- `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`
- `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`
- `JWT_SECRET`, `JWT_EXPIRED`

## Run Manually (Local Node.js)

From the repo root:

```bash
pnpm install
cd auth-service
npx prisma db push --accept-data-loss --config prisma.config.ts
pnpm run start:dev
```
