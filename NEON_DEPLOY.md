# S2R2 IMS — Neon PostgreSQL Deployment Guide

Neon is serverless PostgreSQL — same PostgreSQL engine, same schema, same Prisma
code. Nothing in the application changes; only the connection strings change.

---

## 1. Create the Neon project

1. Go to https://console.neon.tech and sign in (free tier is enough to start).
2. Create a **Project** — name it `s2r2-inventory`, pick the region closest to
   your users (e.g. `aws ap-southeast-1 Singapore` for India).
3. Neon creates a database named `neondb` automatically. You can keep it or
   create one called `s2r2_inventory` in the Neon console (Project → SQL Editor):

   ```sql
   CREATE DATABASE s2r2_inventory;
   ```

## 2. Copy the two connection strings

In the Neon console: **Project Dashboard → Connection Details**.

You need BOTH strings:

| Variable   | Which string                              | Used for                          |
|------------|-------------------------------------------|-----------------------------------|
| `DATABASE_URL` | **Pooled** — hostname contains `-pooler` | App runtime queries (Prisma client) |
| `DIRECT_URL`   | **Direct** — hostname has NO `-pooler`    | Migrations / `prisma db push` (DDL) |

Both end with `?sslmode=require`. Never commit them — they contain the password.

## 3. Point the backend at Neon (local machine → Neon)

Edit `backend/.env`:

```env
DATABASE_URL="postgresql://USER:PASSWORD@HOST-pooler.REGION.aws.neon.tech/s2r2_inventory?sslmode=require"
DIRECT_URL="postgresql://USER:PASSWORD@HOST.REGION.aws.neon.tech/s2r2_inventory?sslmode=require"

PORT=4000
NODE_ENV=production
JWT_SECRET="<choose a long random secret>"
FRONTEND_URL="https://<your-vercel-domain>"
OWNER_SIG=ab33e31dfa52e6d0087078fd205645d09832a8048cc09426c8e759bc8f131ad4
TRIAL_LICENSE_KEY=Civitas@admin0919
```

Then create the schema and seed S2R2 data on Neon:

```bash
cd backend
npm run db:neon        # prisma migrate deploy (uses DIRECT_URL) + seed
# or, for a first-time push without migration history:
npm run db:neon:push   # prisma db push (uses DIRECT_URL) + seed
```

Switch back to local development anytime by restoring the local
`DATABASE_URL` / `DIRECT_URL` lines in `backend/.env`.

## 4. Deploy the backend (Railway)

1. Push this repo (`S2R2-ATLAS-IMS-NeonDB`) to GitHub.
2. On https://railway.app → **New Project → Deploy from GitHub repo** → select
   this repo, root directory `backend/` (the included `Dockerfile` and
   `railway.json` are pre-configured).
3. In Railway → **Variables**, set the same env vars as step 3 (both Neon URLs,
   `JWT_SECRET`, `FRONTEND_URL`, `OWNER_SIG`, `TRIAL_LICENSE_KEY`).
4. Railway runs `npm run start:railway` which executes
   `prisma migrate deploy` before starting the server — the Neon schema stays
   in sync on every deploy.
5. Railway gives you a public URL like `https://<app>.up.railway.app` — this is
   your backend API base URL.

## 5. Deploy the frontend (Vercel)

1. On https://vercel.com → **Add New → Project** → import the same GitHub repo.
2. Set **Root Directory** to `frontend/` (Next.js is auto-detected).
3. Environment variable:

   ```env
   NEXT_PUBLIC_API_URL=https://<app>.up.railway.app
   ```

4. Deploy. Update `FRONTEND_URL` on Railway to the Vercel domain so CORS allows
   it, then redeploy the backend.

## 6. Verify

- `https://<railway-app>.up.railway.app/health` → returns ok
- Open the Vercel URL → login with `sandeep / Sandeep@2025`
- Neon console → Tables → you should see all 19 tables with seeded S2R2 rows

---

## Local ↔ Neon cheat sheet

| Task                          | Command                          | Needs                        |
|-------------------------------|----------------------------------|------------------------------|
| Create tables + seed (local)  | `npm run db:setup`               | local URLs in `.env`         |
| Create tables + seed (Neon)   | `npm run db:neon`                | Neon URLs in `.env`          |
| Apply pending migrations      | `npx prisma migrate deploy`      | `DIRECT_URL` set             |
| Browse data                   | `npx prisma studio`              | whichever URL is set         |
| Reset local DB from scratch   | `npm run db:reset`               | local URLs (destructive!)    |

Notes:
- Never run `db:reset` while pointed at Neon URLs — it drops all tables.
- Prisma uses `DATABASE_URL` (pooled) for app queries and `DIRECT_URL`
  (direct) for schema changes — this is already wired in
  `backend/prisma/schema.prisma` (`datasource db { url / directUrl }`).
- Neon scales to zero: the first query after idle may take ~500 ms to wake
  the compute. Keep the Neon compute auto-suspend at the default for the
  free tier, or raise it if you want instant responses.
