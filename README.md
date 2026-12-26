# TalktoPlacement

Career and placement-preparation platform: courses, practice tests, mock interviews, mentorship, resumes, and placement tracking for students, mentors, and admins.

| Part | Stack | Docs |
|---|---|---|
| `frontend/` | Next.js 16, React 19, TypeScript, Tailwind CSS 4, TanStack Query | [frontend/README.md](frontend/README.md) |
| `backend/` | ASP.NET Core 8 modular monolith, EF Core, PostgreSQL | [backend/docs](backend/docs) |
| `deploy/`, `docker-compose*.yml`, `Caddyfile` | VPS deployment (Docker, nginx or Caddy) | [backend/docs/deployment/deployment.md](backend/docs/deployment/deployment.md) |

`frontend/` is its own git repository. This root repository tracks the backend and deployment files, and ignores `frontend/`.

## Local development

```bash
# 1. Database and code-execution sandbox
docker compose up -d                       # Postgres (schema.sql applied on first start) + Piston

# 2. API on http://localhost:5215
cp backend/.env.example backend/.env       # fill in secrets
dotnet run --project backend/src/CareerPlatform.Api

# 3. Web app on http://localhost:3000
cp frontend/.env.example frontend/.env.local
npm --prefix frontend install
npm --prefix frontend run dev
```

## Checks before committing

```bash
# Backend
dotnet build backend/CareerPlatform.sln
dotnet test backend/CareerPlatform.sln

# Frontend
npm --prefix frontend run check            # typecheck + lint + unit tests
```

## Configuration

- Backend: typed options validated at startup. The sources and their precedence are in [ADR 0002](backend/docs/decisions/0002-configuration-layering.md). Subscription pricing lives only in `backend/application.properties` ([ADR 0003](backend/docs/decisions/0003-single-source-for-pricing.md)).
- Frontend: `frontend/.env.example`. Public values go through `config/environment.ts`, and server-only secrets go through `config/server-env.ts`.
- Production: `.env.prod.example` (API on the VPS). Frontend variables are set in the Vercel project, including `REVALIDATION_SECRET`, `ADMIN_PAGE_KEY`, and `MENTOR_PAGE_KEY`.
- Real secrets are never committed. Only `*.example` templates are tracked.

## API

All routes are under `/api/v1`. Admin routes are under `/api/v1/admin/*`, and self-service routes are under `/api/v1/me/*`. The OpenAPI spec and Swagger UI are served by the API. The client integration guide is [backend/docs/api/README.md](backend/docs/api/README.md).
