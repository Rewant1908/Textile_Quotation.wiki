# Installation, Configuration & Operations Guide

---

## 1. Prerequisites

- **Node.js:** v20+ (tested on Node v22 ESM)
- **MariaDB:** 10.6+ / 11.x (supports triggers, CTEs, `CHECK` constraints, `JSON`)
- **Redis:** Optional for development (caches + BullMQ fall back safely when absent), recommended in production

---

## 2. Setup Steps

```bash
# 1. Install backend & root dependencies
npm install

# 2. Install frontend dependencies
cd frontend && npm install && cd ..

# 3. Configure environment
cp backend/.env.example backend/.env
```

Set required values in `backend/.env`:
- `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`
- `JWT_SECRET` (minimum 32 characters)
- `REDIS_URL` (e.g. `redis://127.0.0.1:6379`)
- AI Provider:
  - Gemini: `AGENT_PROVIDER=gemini`, `GEMINI_API_KEY=...`
  - OpenAI / Groq compatible: `AGENT_PROVIDER=openai`, `OPENAI_API_KEY=...`, `OPENAI_BASE_URL=...`, `AGENT_MODEL=...`

---

## 3. Migrations & Seed Data

```bash
# Apply migrations 001 through 013
npm run migrate

# Verify applied versions
npm run migrate:status

# Optional sample development dataset (rotate default seed passwords before any non-local use)
mariadb -u <user> -p <db_name> < database/seed.sql
```

---

## 4. Running Services

```bash
# Backend API (http://localhost:5000)
npm start            # or `npm run dev`

# Standalone BullMQ Worker (if RUN_WORKER_IN_PROCESS=false)
npm run worker

# Frontend Vite Dev Server (http://localhost:5173)
cd frontend && npm run dev
```

---

## 5. Testing, Linting & Backups

```bash
# Full backend integration & unit suite (29 suites / 133 tests)
npm test

# Frontend lint & production bundle
cd frontend && npm run lint && npm run build

# Compressed SQL backup to backups/
npm run backup

# Load smoke verification
k6 run tests/load/k6-erp-smoke.js
```
