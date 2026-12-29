---
title: Background jobs
sidebar_position: 5
description: BullMQ queues, the worker process, every repeatable job and every email type.
---

# Background jobs

Asynchronous work runs on **BullMQ** over Redis, processed by a separate **worker** process (`worker.js`, pm2 app `nextcybr-worker`).

```mermaid
flowchart LR
  API[API process] -- "emailQueue.add(type, payload)" --> EQ[(email queue)]
  REP[Repeatable schedules] --> SQ[(scheduler queue)]
  REP --> EQ
  EQ --> EW[email.worker.js] --> SMTP[SMTP]
  SQ --> SW[scheduler.worker.js] --> DB[(Postgres)]
  SW --> Stripe
  API -- "NexGen job" --> PQ[(skillsPassportGeneration queue)]
  PQ --> PW[skillsPassport.worker.js] --> OpenAI
```

:::warning Run the worker
`npm run dev` / `npm start` alone **do not** process jobs, so emails, sweeps and Skills Passport generation pile up in Redis. Run `npm run worker` too, or set `ENABLE_INLINE_WORKERS=true` locally.
:::

## Scheduler jobs

Repeatable jobs are registered when the scheduler worker starts (cron patterns, server time).

| Job | Schedule | Does |
| --- | --- | --- |
| `mark-missed-interviews` | every 15 min | `SCHEDULED` interviews past their window → `NO_SHOW` and notify the candidate |
| `send-upcoming-reminders` | every 5 min | Session and webinar reminders inside the lead window (`SESSION_REMINDER`, `WEBINAR_REMINDER`) |
| `mark-no-show-sessions` | every 15 min | Settles elapsed 1:1 sessions from who joined: `COMPLETED` / `NO_SHOW` (mentor credited) / mentor absent (cancelled + refunded) |
| `expire-unpaid-bookings` | every 2 min | Unpaid `PENDING` sessions and registrations past `PENDING_HOLD_MINUTES` → `EXPIRED`, freeing slots and seats |
| `reconcile-webinars` | every 5 min | Completes stuck `LIVE` webinars (marks `ATTENDED`/`ABSENT`, credits the mentor), cancels and refunds never-started ones, retries failed refunds |
| `run-weekly-payout-batch` | Mondays 00:00 | [Mentor payout batch](/features/mentor-payouts#3-weekly-batch) |
| `reconcile-processing-payouts` | hourly at :15 | Resolves payouts stuck in `PROCESSING` against Stripe or Wise |
| `reconcile-subscriptions` | daily 02:40 and 14:40 | Checks overdue or inactive subscriptions with Stripe, then ends, reactivates or resyncs them. Never changes the plan. Up to 500 per run. |
| `sweep-stale-nexgen` | every 5 min | Closes [Skills Passport](/features/skills-passport#generation-jobs) jobs cut off by a crash or deploy |

## Skills Passport generation

The `skillsPassportGeneration` queue runs pathway, plan and exercise generation, 4 jobs at a time and without automatic retries. Each job is a `PassportGenerationJob` row the portal polls. See [Skills Passport](/features/skills-passport#generation-jobs).

## Email jobs

Scheduled email jobs:

| Job | Schedule | Does |
| --- | --- | --- |
| `weekly-summary` | Sundays 00:00 | Weekly activity summary to candidates. Failures are logged per recipient, not retried, so nobody gets it twice. |
| `job-alert-digest` | daily 08:00 | Matching new jobs, sent on each candidate's `JOB_ALERT_FREQUENCY_DAYS` cadence when `jobAlerts` is on |

Event emails are queued by the API as `emailQueue.add("sendEmail", { type, payload })`:

| Area | Types |
| --- | --- |
| Account | `USER_SIGNUP`, `LOGIN_ALERT`, `ACCOUNT_APPROVED`, `ACCOUNT_REJECTED`, `ACCOUNT_DEACTIVATED`, `WAITLIST_WELCOME` |
| Jobs | `JOB_POSTED`, `CANDIDATE_SHORTLISTED`, `APPLICATION_RECEIVED`, `APPLICATION_SUBMITTED`, `APPLICATION_WITHDRAWN`, `APPLICATION_STATUS_CHANGED`, `INTERVIEW_SCHEDULED`, `INTERVIEW_CANCELLED`, `INTERVIEW_MISSED` |
| Support | `TICKET_RECEIVED`, `TICKET_REPLY`, `TICKET_STATUS_CHANGED` |
| Mentorship | `SESSION_BOOKED`, `SESSION_CONFIRMED`, `SESSION_CANCELLED`, `SESSION_RESCHEDULED`, `SESSION_REMINDER`, `SESSION_REQUEST`, `SESSION_REVIEW_SUBMITTED`, `WAITLIST_SLOT_AVAILABLE`, `WEBINAR_REGISTERED`, `WEBINAR_CANCELLED`, `WEBINAR_REMINDER` |
| Money | `PAYMENT_EVENT`, `RENEWAL_NOTICE`, `BOOKING_REFUNDED`, `PAYOUT_RECEIPT`, `PAYOUT_NOTICE`, `ADMIN_ALERT` |
| Digests | `WEEKLY_SUMMARY`, `JOB_ALERT_DIGEST` |

Templates live in `src/templates/templates.js`. Delivery is via Nodemailer with Titan SMTP (`USE_TITAN_EMAIL_SERVICE`, `TITAN_EMAIL_*`) or the generic `NODE_MAILER_*` account. Email links point at `nextcybr.ai` on purpose.

## Operating the queues

- Queue definitions: `src/queues/email.queue.js`, `src/queues/scheduler.queue.js`.
- Repeatable job names are stable, so registrations carry over across deploys.
- Each scheduled sweep handles items in their own `try/catch`, so one bad record can't block the rest.
- Logs: `pm2 logs nextcybr-worker` (see [Deployment](/operations/deployment)).
