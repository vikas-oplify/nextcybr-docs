---
title: Testing & quality
sidebar_position: 3
description: Unit tests, browser tests, smoke tests, formatting and linting, git hooks and CI gates.
---

# Testing & quality

| | Server | Portal | Admin |
| --- | --- | --- | --- |
| Unit tests | Vitest (`tests/`, `*.test.js`) | Vitest (`tests/`) | Vitest (`tests/`) |
| Browser tests | — | Playwright (`e2e/`) | Playwright (`e2e/`) |
| Coverage | `npm run test:coverage` | `npm run test:coverage` | `npm run test:coverage` |
| Format | Prettier (`format:check`) | Prettier | Prettier |
| Lint | — | ESLint 9 flat config (`eslint.config.mjs`) + theme check | ESLint 9 flat config |
| Pre-commit | Husky + lint-staged (Prettier) | Husky + lint-staged (ESLint fix + Prettier) | Husky |
| CI (`ci.yml`) | format, tests, syntax check, `prisma validate` | lint, tests, build, browser tests | format, lint, tests, build, dependency audit, browser tests |

CI is paused until 1 January 2027 (see [Deployment](./deployment.md)), so run these checks yourself before opening a pull request.

## Browser tests

The portal and admin portal run Playwright against a **mocked backend**, so they need no server or database: `npm run test:e2e`. They cover the main pages, layouts, dropdowns, settings, plans and Skills Passport flows. Because the API is mocked, they can't catch a mismatch with the real server.

## Server smoke tests

`prisma/smokeTest*.js` and `prisma/smoke*.js` are scripts that exercise a feature against a **real** database: entitlements, AI usage, plan country pricing, badges, coach transcripts, CV history, saved jobs, mentor payout onboarding/ledger/batch, blackout dates, recruiter tools, roadmap persistence, webhook plan resolution and more. Run them against a disposable copy of the database:

```bash
node prisma/smokeTestEntitlement.js
node prisma/smokeTestMentorPayoutBatch.js
```

## QA accounts

`prisma/seedTestAccounts.js` (enabled by `SEED_TEST_ACCOUNTS`) creates QA accounts on every plan tier. Ask the team for the current QA credentials.

## Before opening a PR

```bash
# server
npm run format:check && npm test
# portal
npm run check && npm test && npm run test:e2e
# admin
npm run format:check && npm run lint && npm test && npm run test:e2e
```
