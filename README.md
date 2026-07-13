# T2T — Telemetry to Test

Capture frontend crashes, inspect user context, and generate Playwright regression tests with AI (Groq).

## Apps

| App | Port | Command |
|-----|------|---------|
| Backend | 5000 | `cd apps/backend && npm run dev` |
| Dashboard | 3000 | `cd apps/dashboard && npm run dev` |
| Sample app | 5173 | `cd apps/sample-app && npm run dev` |

## Setup

### 1. Backend

```bash
cd apps/backend
cp .env.example .env
# Set DATABASE_URL, JWT_SECRET, GROQ_API_KEY
npm install
npx prisma migrate deploy
npx prisma generate
npm run dev
```

### 2. Dashboard

```bash
cd apps/dashboard
cp .env.example .env.local
npm install
npm run dev
```

### 3. Sample app

```bash
cd apps/sample-app
npm install
npm run dev
```

## Demo flow

1. Open http://localhost:3000 → register → create a project.
2. Copy the project API key.
3. Open http://localhost:5173 → paste key → Save & init.
4. Click around, then trigger **Sync crash** (or another scenario).
5. In the dashboard, open the project → crash → **Generate test**.
6. Copy the Playwright test.

## API

- `POST /api/auth/register` / `POST /api/auth/login`
- `GET|POST /api/projects`
- `GET /api/projects/:projectId`
- `GET /api/projects/:projectId/crashes`
- `POST /api/telemetry` (API key in body or `X-API-Key`)
- `GET /api/crashes/:crashId`
- `POST /api/crashes/:crashId/generate`
- `PATCH /api/crashes/:crashId/status`

## Notes

- Keep secrets in `.env` / `.env.local` only (never commit them).
- If Groq is unavailable, the backend falls back to a template Playwright test.
- SDK source lives in `apps/sdk` and is imported by the sample app.
