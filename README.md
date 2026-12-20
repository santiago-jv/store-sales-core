# Store sales core

This repository contains two NestJS APIs, a React client and a Lambda for image processing. The components have independent dependency trees.

| Directory | Responsibility | Local command after `npm ci` |
| --- | --- | --- |
| `auth-api/` | Users, tokens, businesses and points of sale | `npm run start:dev` |
| `inventory-api/` | Inventory and storage integration | `npm run start:dev` |
| `stores-app/` | React interface served by Vite | `npm run dev` |
| `lambdas/size-image-generator/` | Image processing with Sharp | Inspect the handler before invoking it with a test event |

## Local setup

1. Use separate development databases. Review each API's `docker-compose.yaml` and `src/app.module.ts` before starting it. TypeORM schema synchronization can modify tables.
2. For authentication set `MONGODB_URI` and configure `CORS_URLS` for your local client. The auth server listens on port 3000.
3. For inventory configure `POSTGRES_HOST`, `POSTGRES_PORT`, `POSTGRES_USERNAME`, `POSTGRES_PASSWORD`, `POSTGRES_DB` and `SECRET_JWT`. Set `PORT=3001` so both APIs can run at once.
4. Open a terminal in each component, install dependencies there and run the command above. Use isolated AWS resources for storage tests and keep credentials out of Git.

Run `npm run build` in each API and in the client to check compilation independently.
