---
title: Auth & security
sidebar_position: 1
description: Token model, the auth middleware, role and approval guards, rate limits, CORS, headers and input safety.
---

# Auth & security

The user-facing flows are in [Authentication & sessions](/features/authentication). This page covers how the server enforces them.

## Middleware chain

```mermaid
flowchart LR
  R[Request] --> AM["authMiddleware<br/>JWT + session"]
  AM --> AR["authorizeRoles(...roles)"]
  AR --> RA["requireApproved<br/>(publishing only)"]
  RA --> G["plan gates<br/>requireFeature · requireAndConsume · checkAiUsage"]
  G --> V["validateRequest(zodSchema, source)"]
  V --> C[controller]
```

| Middleware | File | Fails with |
| --- | --- | --- |
| `authMiddleware` | `middlewares/auth.js` | 401: missing/invalid/expired token, blacklisted token, revoked/expired/foreign session |
| `authorizeRoles(...)` | `middlewares/auth.js` | 403: role not allowed (dev mode lists allowed and received roles) |
| `requireApproved` | `middlewares/auth.js` | 403: account pending admin approval |
| `requireFeature` / `requireAndConsume` | `services/entitlementService.js` | 403: feature not on plan / limit reached |
| `checkAiUsage` | `middlewares/aiUsage.js` | 403: AI token allowance exhausted |
| `validateRequest(schema, "body"\|"query"\|"params")` | `middlewares/validateRequest.js` | 400 with `errors[]` |
| `authLimits.*` | `middlewares/rateLimiters.js` | 429: too many attempts |

## Tokens

- **Access JWT**: HS256, `ACCESS_TOKEN_SECRET`, 15 minutes, payload `{ id, role, sessionId }`.
- **Refresh JWT**: `REFRESH_TOKEN_SECRET`, 7 days, stored only as a SHA-256 hash on `LoginSession`, rotated on every refresh, with a 60-second reuse grace through `previousRefreshToken`.
- **Cookies** (`utils/cookieOptions.js`): httpOnly, `SameSite=Lax`, `secure` when deployed. Portal: `refreshToken` cookie **6 hours** (re-issued on every refresh, so it slides) and `accessToken` cookie 15 minutes. Admin portal: refresh cookie 7 days.
- **Revocation**: logout puts the access token on a Redis blacklist (`bl_<token>`) and marks the `LoginSession` revoked. `sessionCache.js` caches sessions in Redis and invalidates on every session write, so revocation is immediate.
- Socket.io connections run the same session checks on the handshake cookie.

## Guessing and spraying

- Sign-in, codes, password reset, email checks and social sign-in each have their own limits, by IP, email or both, counted in Redis so they hold across restarts.
- After repeated failed sign-ins for one email, the right password alone isn't enough: a 6-digit code is emailed too. This replaces the old account lock, which let anyone lock someone else out.
- Responses don't reveal whether an account exists. Forgot-password always gives the same reply, a missing account takes as long to check as a real one, and account type or status is shown only after the right password.
- Google and LinkedIn sign-in need an email the provider has verified.
- Admin sign-in supports an emailed second step.

## Transport & headers

| Control | Setting |
| --- | --- |
| Helmet | Default headers. `x-powered-by` disabled. |
| CORS | Allow-list from `utils/allowedOrigins.js` (`CLIENT_URL`, `ADMIN_URL`, `PORTAL_URL`), `credentials: true` |
| Global rate limit | 200 requests / minute / IP (`express-rate-limit`). `trust proxy` is on when deployed so nginx's client IP is used. |
| Per-user limiters | `perUserLimiter` keyed by user id (falls back to IP): webinar register 10/min, cancel 10/min, join/attend/leave 30/min |
| Body limits | JSON and urlencoded 1 MB. File uploads 10 MB (`express-fileupload`, abort on limit). |
| Media | `/api/v1/media` sets `Cross-Origin-Resource-Policy: same-site`. Only images and PDFs open inline; anything else downloads. Resumes and ticket screenshots need a signed-in session. Links last 5 minutes. |
| Framing and CSP | nginx blocks framing by other sites and sends a report-only Content Security Policy that reports to `/api/v1/csp-report` |

## Uploads

`checkUploadedFiles` runs on every request with files:

- The type is decided by the file's **content**, not its name. Files on unexpected fields are rejected.
- Images may be JPEG, PNG, WebP, GIF, AVIF or HEIC. They're re-encoded to WebP, limited to 2560 px a side, and lose their metadata (including location).
- Resumes must be PDF.
- Storage errors never reach the user in detail.

## Input & output safety

- **Strict bodies**: auth handlers reject unknown fields. Zod schemas live in `*.schema.js` and `src/validations/`.
- **HTML**: user-supplied HTML that goes into emails is escaped (`utils/escapeHtml.js`). Rich text is sanitised on render by the frontends (DOMPurify).
- **Errors**: deployed responses never include stack traces or Prisma query text (see [Errors & validation](./errors-validation)).
- **Privacy**: `utils/studentPrivacy.js` strips fields from candidate data shown to others according to visibility and anonymity.
- **Names**: 2–20 characters: letters, spaces, hyphens, apostrophes and full stops. The same rule applies at sign-up and on profile edits.
- **Passwords**: bcrypt, cost 12.

