---
title: Skills Passport
sidebar_position: 3
description: Learning pathways, hands-on practice, live labs, assessments, Cyber Rank and sharing — the rules and limits.
---

# Skills Passport

Candidates learn a cybersecurity skill, practise it on realistic cases, prove it in an assessment and choose what to show recruiters. **NexGen** is the AI that plans the learning and coaches along the way.

**Pro and Pro Plus only.** Free candidates see one menu item that opens an upgrade page.

## The parts

| Menu | What the candidate does there |
| --- | --- |
| **Journey** | Picks a goal (a role, a skill, or just exploring) and follows the pathway NexGen builds |
| **My Training** | Works through courses, lessons, checks, practice cases and labs |
| **Skill Assessments** | Takes an independent test of a skill |
| **View Passport** | Sees rank, verified skills and milestones, and controls sharing |

Hands-on training is available for SOC sign-in investigation, Cloud IAM policy review, KQL investigation, Linux security and web security. Other skills are shown as demos or planned.

## Limits by plan

| | Pro | Pro Plus |
| --- | :-: | :-: |
| Learning pathways / 30 days | 8 | 20 |
| Course outlines / 30 days | 4 | 10 |
| Lessons / 30 days | 40 | 80 |
| Tutor messages / 30 days | 100 | 250 |
| Trainings open at once | 3 | Unlimited |
| Assessments / 30 days | 5 | 20 |
| Live lab time / 30 days | 5 hours | 15 hours |
| NexGen tokens: daily / 30 days | 60k / 600k | 120k / 1.1M |

Candidates who run out of NexGen tokens can buy more: **250K for $3, 500K for $5 or 1.5M for $12**. Bought tokens never expire and are used after the plan's own allowance.

## Business rules

| Rule | Detail |
| --- | --- |
| Failures are free | A pathway, plan or exercise that fails or is cancelled gives its allowance back |
| Lessons | Counted the first time only. Reopening is free. |
| Personalised cases | A NextCybr reviewer checks each new case before the candidate can use it. At most 3 can be waiting. |
| Labs | One at a time, up to 60 minutes, stopped after 20 idle minutes. Resetting keeps the answers. |
| Assessments | KQL and Cloud IAM. No hints or coach. Scored once, on submission. |
| Pass mark | 70% overall and at least 50% on every objective |
| Retake | From 7 days after a failed attempt, at most 2 attempts in 30 days, always with different questions |
| XP and Cyber Rank | Earned from practice, once per activity. Shows **engagement, not proven skill**. Assessments give no XP. |

## Sharing

- **Rank** shows on the profile by default. The candidate can turn it off, and it's hidden at 0 XP.
- **Verified skills** (passed assessments) show on the profile automatically.
- **Current training and milestones** show only after the candidate chooses to show them.
- Recruiters and mentors see rank, verified skills and current training in candidate search too.
- After a downgrade to Free, nothing from the Passport is shown and the public link stops working.
- **Public link.** Off by default. The candidate chooses up to 24 items, and can replace or switch off the link at any time.
- An anonymous candidate's name is never shown.

## Edge cases worth testing

- Free candidate opens `/skills` directly → upgrade page.
- Start a lab, then start another → the first one stops.
- Use up lab minutes mid-lab → the lab stops, and answers are kept.
- Submit an assessment with 75% overall but 40% on one objective → not passed.
- Fail an assessment and retry on day 6 → refused. On day 7 → allowed, with a different form.
- Repeat a completed stage → no extra XP.
- Pause a training at the limit of 3 → it still uses a slot. Finish or leave one → a new one can start.
- Revoke the public link, then open it → "not found".
- Pass an assessment → the skill appears on the public profile without publishing anything.
- Downgrade to Free → rank, skills and the public link all disappear.
- Pay for a token pack and close the tab before returning → tokens are still added, once.

[Engineering detail →](/features/skills-passport)
