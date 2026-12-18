# Deployment

This repository is configured for a single-origin Render deployment: Render builds the Vite frontend, and the Express backend serves `frontend/dist` alongside `/api`. Use the root `render.yaml` Blueprint to create the service.

## Vercel backend-only deployment

The backend exports its Express app from `backend/server.js` and connects to MongoDB on demand, so Vercel can run it as an Express Function.

1. Import the repository into Vercel and set **Root Directory** to `backend`.
2. Use the **Other** framework preset. Leave Build Command and Output Directory empty; Vercel detects the Express `server.js` entry point.
3. Add the production environment variables listed above (`NODE_ENV`, `JWT_SECRET`, `FIELD_ENCRYPTION_KEY`, `MONGO_URI`, `CORS_ORIGIN`, and mail credentials). Set `CORS_ORIGIN` to the exact frontend origin.
4. Deploy the frontend separately. Vercel does not serve this backend's `express.static()` frontend build from the Express Function.

Vercel Functions do not provide a persistent local disk. Resume, assignment, and internship-logo uploads currently use local filesystem storage, so use a durable object-storage service before relying on uploads in a Vercel production deployment. The Render Blueprint above provides a persistent disk for the current storage implementation.

## Before creating the service

1. Push the repository to a Git provider connected to Render.
2. Create a production MongoDB database with TLS, authentication, restricted network access, and a least-privilege application user. Take a protected backup before any data migration.
3. Create these secrets in a password manager or secret manager. Do not put production values in `.env`, `render.yaml`, or source control:
   - `JWT_SECRET`: at least 64 cryptographically random characters.
   - `FIELD_ENCRYPTION_KEY`: 64 random hexadecimal characters, separate from the JWT secret. Back it up securely; losing it makes encrypted application data unreadable.
   - `MONGO_URI`: the production database connection string.
   - `CORS_ORIGIN`: the exact deployed site origin, such as `https://nexus-sdr.onrender.com` (no trailing slash). Set it after the service URL is assigned, then redeploy.
   - `RESEND_API_KEY` and `EMAIL_FROM`: a valid Resend API key and sender address verified with Resend. Do not use a Gmail app password as `RESEND_API_KEY`.
4. For OTP mail, either leave SMTP credentials unset so the app uses Resend, or provide valid SMTP settings. When `SMTP_USER` and `SMTP_PASS` are set, OTP mail uses SMTP first. Application confirmation email uses Resend.

The Blueprint asks for the secret values marked `sync: false`. `CORS_ORIGIN` depends on the URL Render assigns, so update it in the service environment after creation. Keep `COOKIE_SAME_SITE=strict`; frontend pages and API share one origin in this setup.

## Deploy and verify

1. In Render, create a new Blueprint from the repository and provide the requested environment values.
2. Confirm the service is healthy at `/api/health` and serves the frontend at `/`.
3. Check Render logs for successful database connection and server startup. Test registration email, login/session refresh, internship listing, a resume upload, and an admin logo upload using non-production test accounts first.
4. Confirm uploaded files remain available after a redeploy. They are stored under the persistent disk at `/var/data/uploads`.

## Existing database data

Do not point production at the local development database. Review `SECURITY.md` before switching an existing database to production: existing application records and resume files may need a protected backup and the documented encryption migration using the same production `JWT_SECRET` and `FIELD_ENCRYPTION_KEY`. Do not rotate `FIELD_ENCRYPTION_KEY` after storing encrypted records unless you have a planned re-encryption migration.

## Local production build

From the repository root:

```powershell
npm ci --prefix frontend
npm run build --prefix frontend
npm ci --prefix backend --omit=dev
```

Set backend environment variables in the shell/host, then run `npm --prefix backend start`. For local frontend development, run the backend and Vite dev server separately; Vite proxies `/api` to `http://localhost:5000`.
