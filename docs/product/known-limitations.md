---
title: Known limitations
sidebar_position: 7
description: Behaviour that is incomplete, planned or known to be broken today — check here before logging a bug.
---

# Known limitations

Check here before logging a bug or writing a requirement that assumes these work.

## Not built yet

| Area | Limitation |
| --- | --- |
| Recruiter plans | **Shared company workspace** (multiple recruiters per company) and **employee development seats** are defined in the plans but have no product behind them. They're left off the pricing page, and the admin feature matrix marks them **Not built** and locks them. |
| CV upload | **PDF only.** Word (DOC/DOCX) uploads aren't supported. |
| Challenges (candidate menu) | Placeholder screen |
| Admin portal | No way to create or edit users (they can be retired and restored). No job, applicant or hire reports. **Reports** and **Settings** screens are placeholders. |
| Skills Passport | Most of the catalogue is planned or a demo. Assessments exist only for KQL investigation and Cloud IAM. |
| Mentor payouts by Wise | Not automatic. The team prepares each payout and pays it in Wise. |
| Currency | All mentor prices and payments are in **USD** |

## Known issues

| Issue | Detail |
| --- | --- |
| Pausing a training doesn't free its slot | Some Skills Passport messages and plan descriptions say it does. Only finishing or leaving a training frees the slot. |

## Behaviour that is intended (not bugs)

| Behaviour | Why |
| --- | --- |
| A Free recruiter's third job is posted as **Archived** | Free plans have 2 active jobs. The job is kept, not lost. |
| Removing a shortlisted candidate doesn't give back a monthly addition | The monthly cap counts additions, not current size |
| A candidate who no-shows isn't refunded | The mentor turned up and is paid |
| Re-opening a saved match run doesn't use a run | Only fresh AI runs count |
| A deleted ticket or blog post can't be found again in the app | Deletes are soft: the record is kept for the record, but hidden everywhere. Restoring one needs an engineer. |
| Cyber Coach isn't in the menu | It was replaced there by the Skills Passport. The page still works by link. |
| Restoring a retired account doesn't bring back its paid plan | The subscription was cancelled in Stripe. The user has to subscribe again. |
| A paid booking disappears from the mentor's list after 15 minutes | The candidate didn't finish paying, so the hold expired |
| Plan limit changes don't apply instantly everywhere | Changes made in the admin portal can take up to about a minute to apply |
| Portal sign-out after a few idle hours | The session ends after about 6 hours of inactivity |

[Engineering view of these gaps →](/apps/admin-portal#known-gaps-as-of-this-sync)
