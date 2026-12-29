---
title: System architecture
sidebar_position: 3
description: Runtime topology, request lifecycle, server layering and the main cross-cutting mechanisms.
---

# System architecture

NextCybr runs as two frontends and one backend, deployed together on a single VPS behind Cloudflare and nginx, with managed PostgreSQL and Redis. Live training labs run on a separate host.

## Runtime topology

```mermaid
flowchart TB
  U[Browser] --> CF[Cloudflare] --> NG[nginx · TLS]
  subgraph VPS
    NG -->|"nextcybr.ai · dev.nextcybr.ai"| PORTAL["Next.js portal<br/>(next start)"]
    NG -->|"/api/v1/* · /socket.io/*"| API
    NG -->|"admin.nextcybr.ai<br/>static files"| ADMIN["Admin SPA build"]
    NG -->|"api.nextcybr.ai"| API
    subgraph pm2
      API["nextcybr-server<br/>server.js · cluster"]
      WK["nextcybr-worker<br/>worker.js · fork"]
    end
  end
  API --> PG[(PostgreSQL)]
  API --> RD[(Redis)]
  WK --> RD
  WK --> PG
  WK --> OAI
  API <--> WISE[Wise payouts]
  API --> LAB[Lab broker · separate host]
  API --> S3[(S3 + CloudFront)]
  API <--> STRIPE[Stripe + Connect]
  API --> OAI[OpenAI]
  API --> AG[Agora token minting]
  WK --> SMTP[SMTP · Titan / Nodemailer]
```

- **nginx** (config in `nextcybr-server/nginx/`) terminates TLS, serves the admin portal's static files and sets the security headers. On the portal hosts it sends `/api/v1/` and `/socket.io/` to the API, so the browser talks to one origin and cookies stay first-party.
- **pm2** (`ecosystem.config.cjs`) runs two apps: `nextcybr-server`, the HTTP and Socket.io process in cluster mode, and `nextcybr-worker`, the BullMQ consumer in fork mode (email, scheduler and Skills Passport generation queues). The web process never drains queues itself unless `ENABLE_INLINE_WORKERS=true`. That setting is for local dev only.
- **Socket.io** runs inside the API process. The Redis adapter is attached, so the worker can push live notifications too. The API runs as a single pm2 instance, and scaling out still needs sticky sessions (see [Real-time](/backend/realtime)).

## Request lifecycle (server)

`app.js` builds the Express app in this order:

```mermaid
flowchart LR
  A["/api/v1/payment<br/>Stripe + Wise webhooks<br/>(raw body)"] --> B["/health"]
  B --> C[helmet] --> D[CORS allow-list] --> E["rate limit<br/>200 req/min/IP"]
  E --> F[morgan · cookie-parser · fileUpload 10 MB · checkUploadedFiles · json 1 MB]
  F --> G[entitlementRequestScope]
  G --> H[Route: authMiddleware → authorizeRoles → gates → validateRequest → controller]
  H --> I[404] --> J[errorHandler]
```

1. **Webhooks first.** Stripe and Wise routes mount before the JSON parser so signature verification sees the raw body.
2. **Health** (`/health`, `/api/v1/health`) answers before CORS, so load balancers and deploy scripts work without an `Origin` header.
3. **CORS** allows only origins from `allowedOrigins.js`, built from `CLIENT_URL`, `ADMIN_URL` and `PORTAL_URL`, with `credentials: true`.
4. **`checkUploadedFiles`** checks every uploaded file by its content and rejects files on fields the API doesn't expect.
5. **`entitlementRequestScope`** gives each request one shared plan lookup, so several gates on one route don't re-query the plan.
6. **Per route:** [`authMiddleware`](/backend/auth-security) → `authorizeRoles(...)` → [plan gates](/backend/entitlements) (`requireFeature`, `requireAndConsume`, `checkAiUsage`) → Zod `validateRequest` → controller wrapped in `tryCatchBlockHandler`.
7. **Errors** go through `CustomError` and the global [`errorHandler`](/backend/errors-validation).

## Server layering

```text
nextcybr-server/
├── server.js            HTTP + Socket.io bootstrap, graceful shutdown
├── worker.js            BullMQ workers (email, scheduler, Skills Passport)
├── app.js               Express app factory and route mounting
├── labBroker.js         Lab broker, deployed only to the lab host
├── prisma/              schema.prisma, migrations, seeds, smoke tests
└── src/
    ├── modules/<domain>/   *.routes.js → *.controller.js (+ *.schema.js Zod)
    ├── services/           Cross-module logic (AI, plans, skillsPassport/)
    ├── middlewares/        auth, aiUsage, rateLimiters, validateRequest, errorHandler
    ├── queues/ workers/    BullMQ queue definitions and processors
    ├── lib/                S3, media, skillsPassport/ (engines, labs)
    ├── utils/              socket.js, tokens, cookies, email, timezone, CSV, …
    ├── constants/          status codes, CV templates, education levels
    └── templates/          Email HTML templates
```

Routers declare middleware chains. Controllers hold request logic. Code shared by more than one module goes in `services/`. Mentor code is split into one controller per area (`mentorSession`, `mentorWebinar`, `mentorPayout`, …) plus `mentor.shared.js` for constants and helpers.

## Frontend architecture

| | Portal | Admin portal |
| --- | --- | --- |
| Routing | Next.js App Router. `(static)` public pages, `(protected)` signed-in app, `onboarding/[id]` | React Router 7 in `src/App.jsx`. Everything behind `PrivateRoute` except `/signin` |
| Access control | Edge `middleware.js` + `constants/routeAccess.js` | `PrivateRoute` + admin session check |
| State | Redux Toolkit (`store/`) | Redux Toolkit (`src/store/slices`) |
| HTTP | Axios (`utils/axios.js`, `withCredentials`) with a queued refresh-on-401 interceptor. Base `NEXT_PUBLIC_API_URL=/api/v1/client`, same origin via nginx. Server-side fetches use `BACKEND_API_URL`. | Axios instance (`src/utils/axiosInstance.js`) with admin refresh flow, base `VITE_API_BASE_URL` |
| Real time | `socket.io-client` (chat, presence, notifications) | — |
| Video | `agora-rtc-sdk-ng` (sessions, webinars, interviews) | — |
| Lab terminal | xterm (Skills Passport labs) | — |
| Payments | `@stripe/react-stripe-js` (bookings), Stripe Checkout redirect (plans, NexGen tokens) | — |

See [Candidate portal](/apps/portal) and [Admin portal](/apps/admin-portal).

## Cross-cutting mechanisms

| Mechanism | Where | Guide |
| --- | --- | --- |
| JWT access/refresh with rotating refresh tokens and revocable `LoginSession`s | `middlewares/auth.js`, `modules/auth` | [Auth & security](/backend/auth-security) |
| Plan features, quotas and capacity limits | `services/entitlementService.js` | [Entitlements engine](/backend/entitlements) |
| AI token reservation and settlement | `middlewares/aiUsage.js` | [AI services & usage](/backend/ai-services) |
| Real-time chat, presence and notification push | `utils/socket.js` | [Real-time](/backend/realtime) |
| Skills Passport generation, engines and labs | `services/skillsPassport`, `lib/skillsPassport` | [Skills Passport](/features/skills-passport) |
| Emails, reminders, sweeps, payout batches | `queues/`, `workers/` | [Background jobs](/backend/background-jobs) |
| Stripe billing, bookings, Connect and Wise payouts | `modules/subscription`, `modules/webhook`, `modules/mentor/payout*` | [Integrations](/backend/integrations) |
