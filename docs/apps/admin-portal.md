---
title: Admin portal
sidebar_label: Admin portal (nextcybr-admin-portal)
sidebar_position: 2
description: The internal back-office — every screen, what it does and the API it calls.
---

# Admin portal (`nextcybr-admin-portal`)

A Vite + React 19 single-page app for NextCybr staff, served as static files at `admin.nextcybr.ai`. Every API call goes to `/api/v1/admin/*` (or the admin variants of shared routers) with an `ADMIN` token.

## Stack

React Router 7 · Redux Toolkit · Tailwind CSS v4 + Radix primitives · React Hook Form · Axios (`src/utils/axiosInstance.js`, admin refresh flow) · Tiptap (blog) · Recharts (dashboard) · S3 presigned uploads (`src/utils/uploadToS3.js`).

```text
src/
├── App.jsx            Route table (all routes behind PrivateRoute except /signin)
├── api/               adminApi, authApi, blogApi, entitlementApi, payoutApi, planApi, skillsPassportApi, …
├── module/<area>/     screens/ + components/ per area
├── pages/             Approvals listing and modals
├── screens/           Sign-in, user detail, dashboard shell
├── store/slices/      Redux state per area
└── components/        Layout, tables, skeletons, EntityListScreen, InDev
```

## Screens

The menu is grouped into People, Billing, Content and System (`components/layout/pages.js`). Lists keep their search, filters and page in the URL, and a failed load shows a retry button.

| Route | Screen | What admins do | Main endpoints |
| --- | --- | --- | --- |
| `/dashboard` | `DashboardStatsScreen` | KPIs over a chosen period: users by role, active and closed jobs, free vs paid plan split, support tickets by status | `GET /admin/get-dashboard-stats` |
| `/approvals` | `ApprovalsListing` | Approve, reject or bulk-approve pending mentors and recruiters | `/admin/approvals/*` |
| `/waitinglist` | `WaitingListScreen` | Launch waitlist and CSV export | `/client/coming-soon/notify-emails[/export]` |
| `/students` · `/company` · `/mentors` | `StudentScreen` · `CompanyScreen` · `MentorScreen` | Search, filter and open users | `GET /admin/get-users` |
| `/:userType/detail` | `UserDetail` | Full profile, subscription invoices, mentorship purchases and, for candidates, Skills Passport progress. [Retire](/features/settings#retiring-an-account-admin), restore or reactivate the account. Deleted accounts can be opened too. | `GET /admin/get-user`, `/admin/get-all-invoices?id=`, `/admin/get-user-purchases` |
| `/blogs` · `/blogs/post-new-blog` | `BlogScreen` · `CreateBlogScreen` | Write, preview, edit and delete posts with images (delete is soft: the post is set `INACTIVE`) | `/admin/blog`, `DELETE /admin/blogs/:id`, `/admin/uploads/*` |
| `/entitlements` | `EntitlementsScreen` | **Plans tab**: create/edit plans, per-country prices, the plan × feature matrix, assign a plan to a user. **Feature definitions tab**: the registry. | `/admin/dynamic-plans`, `/admin/plans/:id/features`, `/admin/plans/:id/country-prices`, `/admin/plans/:id/assign`, `/admin/feature-definitions` |
| `/subscription-discounts` | `SubscriptionDiscountsScreen` | Create and edit platform discount codes | `/admin/subscription-discounts` |
| `/payments` | `PaymentList` | Subscriptions, invoices and mentor-service purchases | `/admin/get-all-subscriptions`, `/admin/get-all-invoices`, `/admin/get-all-mentor-services` |
| `/payouts` · `/payouts/:payoutId` | `PayoutList` · `PayoutDetail` | Weekly payouts and their transactions, manual reconcile | `/admin/get-all-payouts`, `/admin/payouts/:id`, `POST …/reconcile` |
| `/payout-accounts` | `PayoutAccounts` | Mentors' Stripe Connect status | `/admin/payout-accounts` |
| `/wise-payouts` | `WisePayouts` | Mentors due a Wise payout, Wise balances, prepare and cancel transfers | `GET /admin/wise-payouts[/due]`, `POST /admin/wise-payouts`, `POST /admin/payouts/:id/cancel` |
| `/passport-content` · `/passport-content/:caseId` | `PassportContent` · `PassportCaseReview` | Review Skills Passport cases, run the sandbox check, turn live labs on or off | [Admin API](/reference/api/admin) |
| `/nexgen-ai-spend` | `NexGenAiSpend` | NexGen model usage and cost | [Admin API](/reference/api/admin) |
| `/mentorship-activity` | `MentorshipActivityScreen` | All sessions and webinar registrations. Admin cancel (with refund). | `/admin/sessions/:id/cancel`, `/admin/webinar-registrations/:id/cancel` |
| `/support` · `/support/ticket` | `SupportTicketListing` · `SupportRequestScreen` | Ticket queue, conversation, status and priority changes, delete a ticket from the queue or the ticket page (soft delete) | `/admin/support/*` (`PATCH …/tickets/priority`, `DELETE …/tickets/:id`) |
| `/reports` · `/settings` | `InDev` | Placeholder, not built yet. Left out of the menu. | — |
| `/subscriptions` | — | Redirects to `/entitlements` | — |

## Known gaps (as of this sync)

:::warning Frontend ↔ API mismatches
- **Unused wrapper that points at a missing route.** `createSupportTicketApi` (`POST /admin/support/tickets`) isn't called anywhere and the server has no such route. Admin-created tickets were descoped.
- **Server features with no admin UI yet.** Create users (`POST /admin/create-user[-with-profile]`), edit users (`PATCH /admin/update-user`), and the job, applicant and hired-candidate reports (`/admin/get-all-jobs`, `/admin/job-details`, `/admin/get-company-jobs`, `/admin/get-student-job-applications`, `/admin/job-applications`, `/admin/hired-candidates`).
:::

## Plan changes take effect immediately

Features with no product behind them yet (`src/constants/unbuiltFeatures.js` on the server, returned as `notBuilt: true`) show a **Not built** badge in both tabs. Their matrix controls are locked, so their seeded values are kept but can't be changed until the feature ships.

Saving a plan's feature matrix calls `invalidatePlanCache(planId)` on the server, so the change applies right away on that instance. Other cluster instances pick it up within the 60-second cache TTL. See [Entitlements engine](/backend/entitlements#caching).

## Scripts

`npm run dev` (Vite with `--host`) · `npm run build` · `npm run lint` · `npm run format:check` · `npm test` (Vitest) · `npm run test:e2e` (Playwright, backend mocked).
