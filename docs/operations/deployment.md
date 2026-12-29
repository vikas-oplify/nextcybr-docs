---
title: Deployment
sidebar_position: 2
description: How each app is deployed — GitHub Actions, manual deploys, nginx, pm2 and migrations.
---

# Deployment

All three apps deploy to **one VPS** from `master`, through each repo's `.github/workflows/deploy.yml` (on push, or a manual `workflow_dispatch`). Work goes in through pull requests to `development`, which is then released to `master`. Each workflow allows one deploy at a time.

:::caution GitHub Actions are paused until 1 January 2027
CI and deploy workflows are switched off in the three app repos until then. Run the [checks](./testing.md#before-opening-a-pr) locally and deploy by hand: `deploy.sh` for the server, `scripts/deploy-manual.sh` for the portal and admin portal.
:::

```mermaid
flowchart LR
  PR[PR merged to master] --> GA[GitHub Actions]
  subgraph CI
    GA --> T[Tests / lint / validation]
    T --> B["Build (portal, admin)<br/>with Doppler secrets"]
  end
  B -->|scp artefact| VPS
  T -->|ssh deploy.sh| VPS
  subgraph VPS["VPS"]
    NG[nginx] --> PM[pm2: nextcybr-server · nextcybr-worker · portal]
    NG --> ST[admin static build]
  end
```

## Server

1. **Pre-deploy validation** (CI): `npm ci`, `prisma generate`, unit tests, syntax checks, `prisma validate`.
2. **Deploy** (CI over SSH runs `deploy.sh` on the VPS):
   1. Check out `origin/master`, or the commit passed as an argument to roll back.
   2. Install packages and fetch secrets.
   3. `prisma migrate deploy` and `prisma generate`.
   4. Seed. The Skills Passport seeds are **create-only**: they never change existing cases, plan values or admin edits, and new assessment forms wait for review.
   5. `pm2 startOrReload`: the new process is up before the old one stops.

Rolling back code doesn't undo migrations, so a migration must work with the previous version too.

:::danger Migrations run on deploy
`prisma migrate deploy` runs against the deployed database on every server deploy. Test new migrations on a **copy** of the database first, never on your only local DB, and never by hand on the deployed one. Never run `seedEntitlementSystem.js` there: it rewrites every plan.
:::

## Portal

The portal is built **off the VPS**, uploaded, swapped in and health-checked. If the check fails, the previous build is put back. `scripts/deploy-manual.sh` does the same from a developer's machine. Vercel preview checks on pull requests are known to fail and can be ignored, because deployments don't use Vercel.

## Admin portal

Built off the VPS in the same way. The static files are uploaded and swapped in, and nginx serves them at `admin.nextcybr.ai`.

## Lab host

Live training labs run on a separate host with its own small service, the lab broker (`npm run labs:broker`). It isn't part of the server deploy.

## nginx

`nextcybr-server/nginx/` holds the site config:

| Host | Routes |
| --- | --- |
| `nextcybr.ai`, `www.nextcybr.ai`, `dev.nextcybr.ai` | `/` → portal. `/api/v1/` and `/socket.io/` → API. |
| `admin.nextcybr.ai` | Static admin SPA (cached `/assets/`) |
| `api.nextcybr.ai` | API |

nginx also sets the security headers for pages. Only approved origins may frame the site, and a report-only Content Security Policy sends violations to `/api/v1/csp-report`. Cloudflare sits in front of nginx.

## Operating the deployed apps

```bash
pm2 ls
pm2 logs nextcybr-server --lines 200
pm2 logs nextcybr-worker --lines 200
curl -s localhost:<PORT>/health
```

- **Health checks**: `GET /health` and `GET /api/v1/health` return `{ status: "UP", uptime }`.
- **Graceful shutdown**: `server.js` closes HTTP, Socket.io, Prisma and Redis on SIGTERM so pm2 reloads drop no requests.
- **Alerts**: payout and refund problems are emailed to `ADMIN_ALERT_EMAIL` and tagged `[ALERT]` in the logs.
