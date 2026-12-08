# Deploying Twenty Frontend on Vercel

This repository includes a `vercel.json` configured to build and deploy the **Twenty Frontend (`twenty-front`)** on Vercel.

---

## 1. Important Architecture Note

Twenty CRM is composed of two primary components:
1. **Frontend (`twenty-front`)**: React SPA built with Vite. **This runs on Vercel.**
2. **Backend (`twenty-server`)**: NestJS server with BullMQ queues, WebSockets, and cron jobs, requiring PostgreSQL and Redis. **This cannot run on Vercel** (because Vercel is a serverless platform without persistent processes or WebSocket support).

To have a fully operational CRM, you host the backend on a container-compatible platform (such as [Railway](https://railway.app), [Render](https://render.com), [Fly.io](https://fly.io), or any VPS running Docker Compose), and point your Vercel deployment to it.

---

## 2. Deploying on Vercel

1. **Import Repository**:
   - Go to [vercel.com/new](https://vercel.com/new) and import `somya-ctrl/twenty`.
2. **Project Settings**:
   - **Framework Preset**: Vite
   - **Build Command**: `yarn && npx nx build twenty-shared && npx nx build twenty-front` (automatically picked up from `vercel.json`)
   - **Output Directory**: `packages/twenty-front/build` (automatically picked up from `vercel.json`)
3. **Environment Variables**:
   Under the **Environment Variables** section in Vercel, add:
   | Variable | Value | Description |
   | :--- | :--- | :--- |
   | `REACT_APP_SERVER_BASE_URL` | `https://your-twenty-backend.com` | URL of your deployed Twenty backend instance |
   | `VITE_BUILD_SOURCEMAP` | `false` | Disables sourcemaps to speed up production builds |

---

## 3. Backend Deployment (Docker Compose / Cloud)

For the backend, copy `packages/twenty-docker/.env.example` to `packages/twenty-docker/.env` on your server:

```env
TAG=latest
SERVER_URL=https://your-twenty-backend.com
FRONTEND_URL=https://your-vercel-app.vercel.app

# Database & Cache
PG_DATABASE_USER=postgres
PG_DATABASE_PASSWORD=your_secure_password
PG_DATABASE_HOST=db
PG_DATABASE_PORT=5432
PG_DATABASE_NAME=default
REDIS_URL=redis://redis:6379

# Generate a 32-character random string (e.g. openssl rand -base64 32)
ENCRYPTION_KEY=replace_with_a_32_byte_secret
APP_SECRET=replace_with_a_random_secret

STORAGE_TYPE=local
```

Then start the backend services:
```bash
docker compose up -d
```
