# Schedule Service

GraphQL scheduling service (customers, doctors, schedules) built with NestJS + Prisma + Postgres + Redis.

## Endpoints

- GraphQL Playground: `http://localhost:3002/graphql`

## Environment Variables

This service expects:

- `PORT` (default `3002`)
- `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USERNAME`, `DB_PASSWORD`
- `REDIS_HOST`, `REDIS_PORT`, `REDIS_PASSWORD`
- `JWT_SECRET`, `JWT_EXPIRED`
- `EMAIL_USER`, `EMAIL_PASSWORD` (for notification emails)

## Run Manually (Local Node.js)

From the repo root:

```bash
pnpm install
cd schedule-service
npx prisma db push --accept-data-loss --config prisma.config.ts
pnpm run start:dev
```
