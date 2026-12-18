# CommunityHub

[English](README.md) · Kurmancî

CommunityHub platformek e ji bo birêvebirina civakan, endam, hevdîtin, kar û çalakiyên wan ên civakî. Ev depo monorepoyek e ku hem frontenda webê û hem jî backenda APIyê li cihekî tenê digire, da ku her du sepan bi hev re werin pêşxistin, guhertokirin û nirxandin.

## Avahiya depoyê

```
CommunityHub/
├── backend/            NestJS API (TypeORM, PostgreSQL, Redis, WebSockets)
├── frontend/           Next.js web application (React, Tailwind CSS, next-auth)
├── .github/
│   └── workflows/      CI and deployment workflows
├── docker-compose.yml  Full local stack: database, cache, API, and web
├── .env.example        Environment template used by Docker Compose
└── README.md
```

Her sepan `package.json`, lockfile û `.env.example` a xwe diparêze, da ku ew bi serê xwe werin sazkirin û bicîhkirin. Dîroka tevahî ya her du projeyan di vê depoyê de hatiye parastin.

## Stacka teknolojiyê

Backend:
- NestJS 11 bi mîmariyeke CQRS û modular
- TypeORM bi PostgreSQL
- Redis û Bull ji bo karên paşxanê
- WebSockets ji bo agahdariyên rast-dem
- Passport bi JWT û Google OAuth
- Referansa APIyê ya Swagger û Scalar

Frontend:
- Next.js 16 bi App Router û React 19
- Tailwind CSS û Radix UI
- next-auth ji bo rastkirinê
- Axios ji bo gihîştina APIyê

## Pêdivî

- Node.js 20 an nûtir
- npm 10 an nûtir
- Docker û Docker Compose (ji bo herikîna karê bi containeran)

## Destpêka bilez bi Docker Compose

Ev riya herî bilez e ji bo xebitandina tevahiya stackê (PostgreSQL, Redis, backend û frontend) bi fermanekê tenê.

1. Pelê jîngeha xwe ji şablonê biafirîne:

   ```bash
   cp .env.example .env
   ```

   `.env` veke û herî kêm `JWT_SECRET` û, heke tu têketina Google bi kar tînî, nirxên `GOOGLE_*` diyar bike.

2. Her tiştî bide destpêkirin:

   ```bash
   docker compose up --build
   ```

3. Sepanan veke:

   | Servîs         | URL                                 | Not                               |
   | -------------- | ----------------------------------- | --------------------------------- |
   | Frontend (web) | http://localhost:3001               | Sepana Next.js                    |
   | Backend (API)  | http://localhost:3000/api           | Sepana NestJS, rê di bin /api de  |
   | Referansa APIyê | http://localhost:3000/api/reference | Belgeyên APIyê yên înteraktîf ên Scalar |
   | PostgreSQL     | localhost:5433                      | Ji porta containerê 5432 hatiye nexşekirin |
   | Redis          | localhost:6379                      | Cache û rêza karan                |

4. Stackê rawestîne:

   ```bash
   docker compose down
   ```

   Ji bo jêbirina volumeyên database û cacheyê jî, `docker compose down -v` bixebitîne.

### Vebijarkî: pgAdmin

pgAdmin di bin profîla `tools` de berdest e, ji ber vê yekê ew bi pêşdanasînê dest pê nake:

```bash
docker compose --profile tools up
```

Paşê ew li http://localhost:5050 bi nirxên `PGADMIN_DEFAULT_EMAIL` û `PGADMIN_DEFAULT_PASSWORD` ên ji `.env` a te tê pêşkêşkirin.

### Vebijarkî: gatewaya yek-origin

Bi pêşdanasînê API û sepana webê li ser portên cuda dixebitin. Heke tu yek originê tercîh dikî, ku CORSê jî ji holê radike, stackê bi override a gatewayê bide destpêkirin:

```bash
docker compose -f docker-compose.yml -f docker-compose.gateway.yml up --build
```

Paşê her tişt bi rêya reverse proxyeke Traefik li ser porta 8080 tê pêşkêşkirin:

| URL                       | Pêşkêş dike |
| ------------------------- | ------- |
| http://localhost:8080     | Sepana webê |
| http://localhost:8080/api | API     |

Her du portên rasterast (3000 û 3001) jî berdest dimînin, ji ber vê yekê tu dikarî kîjan şêwazê tercîh dikî bi kar bînî.

## Pêşxistina herêmî bê Docker

Heke tu tercîh dikî ku sepanan rasterast bixebitînî, instanceke PostgreSQL û Redisê bi xwe bide destpêkirin (an tenê wan her du servîsan bi `docker compose up postgres redis` bixebitîne), paşê her sepanê bixebitîne.

### Backend

```bash
cd backend
cp .env.example .env      # set DB_HOST=localhost and your secrets
npm install
npm run start:dev
```

API li ser http://localhost:3000 dest pê dike û hemû rê di bin pêşgira `/api` de ne (mînak http://localhost:3000/api/reference). Migrationên databaseê bi rêya skrîptên `migration:*` ên di `backend/package.json` de berdest in.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

Sepana webê bi pêşdanasînê li ser http://localhost:3000 dest pê dike. Ji ber ku backend jî porta 3000 bi kar tîne, dema her du li herêmî dixebitin frontendê li ser portek din bixebitîne (mînak `npm run dev -- -p 3001`), û `NEXT_PUBLIC_BACKEND_URL` wekî bingeha APIyê bi pêşgira `/api` re diyar bike (mînak `http://localhost:3000/api`).

## Guherbarên jîngehê

`.env` a kokê ji aliyê Docker Compose ve tê bikaranîn. Nirxên herî girîng li jêr hatine rêzkirin.

| Guherbar                  | Kî bi kar tîne     | Danasîn                                         |
| ------------------------- | ------------------ | ----------------------------------------------- |
| `DB_HOST`                 | backend, database  | Hosta databaseê (di Dockerê de `postgres`)      |
| `DB_PORT`                 | backend, database  | Porta databaseê                                 |
| `DB_USERNAME`             | backend, database  | Bikarhênerê databaseê                           |
| `DB_PASSWORD`             | backend, database  | Şîfreya databaseê                               |
| `DB_DATABASE`             | backend, database  | Navê databaseê                                  |
| `JWT_SECRET`              | backend            | Secreta ku ji bo îmzekirina tokenên JWT tê bikaranîn |
| `GOOGLE_CLIENT_ID`        | backend            | Client ida Google OAuth                         |
| `GOOGLE_CLIENT_SECRET`    | backend            | Client secreta Google OAuth                     |
| `FRONTEND_URL`            | backend            | Origina CORSê ya destûrdayî ji bo sepana webê   |
| `REDIS_HOST`              | backend            | Hosta Redisê (di Dockerê de `redis`)            |
| `NEXT_PUBLIC_BACKEND_URL` | frontend           | URLya bingehîn a APIyê ji bo gerokê, bi pêşgira `/api` re |

## Portên berdest

| Port | Servîs               |
| ---- | -------------------- |
| 3000 | APIya backendê       |
| 3001 | Sepana webê ya frontendê |
| 5433 | PostgreSQL           |
| 6379 | Redis                |
| 5050 | pgAdmin (tenê tools) |
| 8080 | Gateway (tenê override a gatewayê) |

## Bicîhkirin

Backend bi workfloweke bicîhkirinê ya bi dest li `.github/workflows/backend-deploy.yml` tê, ku komeleya testan dixebitîne û bi SSHê li hosteke EC2 bicîh dike. Ew ji tabloya Actions (`workflow_dispatch`) tê destpêkirin û secretên depoyê `EC2_HOST`, `EC2_USER`, `EC2_SSH_KEY`, `JWT_SECRET`, `GOOGLE_CLIENT_ID` û `GOOGLE_CLIENT_SECRET` hêvî dike. Workflow texmîn dike ku monorepo li ser serverê hatiye checkoutkirin û ji peldanka `backend/` bicîh dike.

## Beşdarî

Ji `main` branchekê ji bo taybetmendiyê biafirîne, heta ku gengaz be guhertinan bi sepana têkildar re sînordar bihêle, û pull requestekê veke. Mirov dikare li ser frontend û backendê bi serê xwe bixebite, û dîrokên wan ji bo `git blame` û `git log --follow` saxlem dimînin.
