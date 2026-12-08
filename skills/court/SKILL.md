---
name: court
description: Stress-test an idea, strategy, pitch, or claim through adversarial arguments, independent juror ballots, and a judge. Use when the user asks for a courtroom review, runs court, or puts an idea on trial.
---

# Court

Write a neutral case brief with the proposition, alternatives raised by the user, constraints, evidence, and unknowns. Use the most recent clearly identified idea if the prompt omits it. Ask only if the case is ambiguous.

Use six jurors by default, three for a quick trial, or three to twelve when requested. Assign separate Codex subagents with fresh contexts. Respect the concurrency limit and recycle slots where supported. If agents are unavailable, offer a clearly labeled single-model review without an independent vote tally.

1. Give the same brief separately to prosecution and defense. Ask each to make its strongest honest case and identify the main uncertainty. Keep facts and assumptions distinct.
2. Share both openings with each advocate and request rebuttals. Freeze the brief, openings, and rebuttals as the trial record.
3. Give each juror the same record and a distinct lens drawn from customer, engineer, operator, accountant, statistician, investor, designer, accessibility reviewer, domain practitioner, competitor, risk reviewer, and skeptical generalist. Keep ballots private until all jurors finish. Require UPHOLD, REVISE, or ABSTAIN, one reason, and what would change it. UPHOLD means pursue the proposition as stated.
4. Count ballots without inventing missing votes. A strict majority of decisive ballots determines the outcome. Report ties and panels without decisive ballots as inconclusive. Give the record and ballots to a separate judge. Ask for the strongest surviving point from each side and specific changes or evidence that could flip votes. Keep this interpretation separate from the tally.
5. Deliver the proposition, tally including abstentions and missing ballots, each lens and reason, and up to three next steps. When producing a written report, save VERDICT.md in a fresh run directory using the active workspace's artifact rules. Treat trial outputs as structured opinions. Conduct the review without taking the proposed action.

Adapted from Alex Chen's MIT-licensed [court-skill](https://github.com/alexyc9381/court-skill).
