# Sahulat Platform

The React/Vite client and Express API live in this repository. Vercel deploys
the Express app as a serverless function and serves the built client assets
from the Vercel CDN; no separate client/server repositories are needed.

## Run locally

Requirements: Node.js 22.12 or newer and npm.

```sh
npm ci
npm run dev
```

The app runs at `http://localhost:3000`. Without `MONGODB_URI`, local
development uses an in-memory preview store. That fallback is disabled in
production.

## Deploy on Vercel

Import this repository into Vercel and keep the **Root Directory** set to the
repository root. The root Express entry point and `vercel.json` select Vercel's
Express framework; the build command compiles the client into `public/`, which
Vercel serves as static assets.

Set these project environment variables for Production and Preview:

- `MONGODB_URI`: persistent MongoDB connection string (required)
- `JWT_SECRET`: long random secret (required)
- `ADMIN_INVITE_CODE`: admin registration invite code
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`:
  optional, required for provider document uploads

Vercel provides `NODE_ENV=production` for deployments. MongoDB is also used
to share short-lived realtime events across serverless instances. Event records
expire automatically after ten minutes.

## Realtime updates

Socket.IO has been replaced with authenticated, role-scoped polling. Polling
speeds up after activity, slows while idle or when a tab is hidden, and backs
off after network failures.
