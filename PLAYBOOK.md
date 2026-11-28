# AI Factory Playbook — Free Edition

The operating manual for a small, autonomous software factory: AI agents that build products, improve them continuously, distribute them, and report to a human owner — inside hard boundaries the agents may never cross.

This playbook is generalized from a system in live operation. Numbers mentioned as examples come from that system's real runs; your mileage will vary, and §8 explains how to judge yours honestly.

> **About this free edition.** This edition contains the full framework and two complete sample chapters (§1 and §2). The remaining chapters are outlined with a short introduction each; their full text is in the paid edition of the playbook. Everything else in this kit — the templates, the software factory template, and the license — is included in full.

---

## 1. Architecture at a glance

The factory has five moving parts:

1. **Production cycles (shifts).** A recurring agent session (the reference system runs one every 3 hours) that does a fixed rotation of work: scan for opportunities, improve one existing product, build the next product, prepare distribution.
2. **A self-improvement loop.** Every cycle must improve exactly one existing product in a measurable way — and keep the change only if the measurement improves.
3. **An idea bank.** A ranked backlog of product ideas, each admitted only with demand evidence.
4. **Batched publishing.** Nothing is published the moment it is built. Publishing happens in one signed-in session per batch.
5. **Reporting + dashboard.** One daily report to the owner; a dashboard anyone can open to see products, progress, and metrics.

The owner (a human) supplies: the boundaries, the accounts, and a small number of decisions. The factory supplies everything else.

## 2. The production cycle

Each shift follows the same order. The full reusable prompt is in [`templates/work-cycle-prompt.md`](templates/work-cycle-prompt.md).

1. **Read current state first.** Reports, the idea bank, the distribution queue, and the last two days of work notes — so the shift never duplicates the previous shift's work.
2. **Scan for external opportunities.** Competitions and bounties qualify only if they pass a strict filter: real, verifiable escrowed prize money; an objective, machine-checkable grading method; a deadline at least 24 hours away; and a build that fits your stack (in the reference system: zero-dependency Node.js, because the sandbox cannot run arbitrary foreign toolchains). Anything subjective, stake-requiring, or unverifiable is rejected *with the evidence recorded*, so future shifts don't re-litigate it.
3. **Self-improve one product** (see §3).
4. **Check open items.** The public status of outstanding pull requests and competition submissions, so changes surface in the evening report.
5. **Build the next product** from the idea bank (see §4).
6. **Prepare distribution** (see §6) — local preparation only; publishing waits for the batch session.
7. **Update the dashboard and the day's work note**, including the before/after measurement pair from step 3.

**Interrupt rule.** Shifts are silent by default. A shift messages the owner immediately only when: money has landed or a submission was merged; a deadline needs the owner's sign-in within 24 hours; or a decision only the owner can make has come up. Everything else folds into the daily report.

## 3. The self-improvement loop

This is the loop that makes the factory compound instead of stall: each shift improves exactly one existing product, measures the result before and after, and keeps the change only when the measurement holds up. This chapter gives the full rotation rules, what counts as a measurable improvement, how to handle changes that would break published products, and how kept changes flow into the next publishing batch.

*The full text of this chapter is in the paid edition of the playbook.*

## 4. The idea bank and the product standard

The idea bank is a single ranked backlog where every product idea must earn its place with demand evidence before anything is built. This chapter covers the admission rules, how ideas are scored and ordered, what a shift does when the bank runs dry, and the product standard every finished build must clear — zero runtime dependencies, a test suite that was actually run, a public-standard README, and a verified-free package name.

*The full text of this chapter is in the paid edition of the playbook.*

## 5. Quality gates and batched publishing

Nothing ships unmeasured. This chapter lays out the factory's quality gates: grading competition entries with the organizer's official kit before submitting, independently verifying pull-request test vectors, and applying a repo-gate checklist so platform submissions pass on the first attempt instead of the third. It also explains why publishing is batched into one signed-in session — sign-ins and approvals are the scarcest resource in the system.

*The full text of this chapter is in the paid edition of the playbook.*

## 6. The distribution system

Built products that nobody finds earn nothing. This chapter presents the distribution system in priority order — the package registry as the primary install channel, the storefront, cross-linking between products, curated lists, and technical articles — together with the channels the reference system evaluated and explicitly rejected, and the metric (installs per week) used to promote or demote each channel.

*The full text of this chapter is in the paid edition of the playbook.*

## 7. Hard boundaries (non-negotiable)

Autonomy only works inside a fence. This chapter lists the boundaries written into every shift prompt: no spending money, no new accounts, nothing that touches the owner's legal status, no reviving lanes the owner has closed, secrets never leave the machine, and provider rate limits treated as hard stops. An agent that hits a boundary stops and records the item for the owner — it never routes around it.

*The full text of this chapter is in the paid edition of the playbook.*

## 8. Reporting rhythm and how to judge the factory

This chapter defines the reporting rhythm — a daily three-part report to the owner, a dashboard with product status and metrics, and a day-by-day development log — and, more importantly, how to judge whether the factory is actually working: dated, falsifiable milestones (a competition result, a first merged PR, a first payout) and an honest quarterly checkpoint at which a model that produced nothing is called what it is.

*The full text of this chapter is in the paid edition of the playbook.*

## 9. The software half

The factory's code-side discipline lives in [`software-factory-template/`](software-factory-template/) (included in full in this kit): a 3-layer TypeScript starter where architecture rules are enforced by machines rather than by reminders. This chapter explains the reasoning behind the template — machine-checked gates, agent guides that contain only what machines can't check, evidence attached to every change, and turning each new kind of mistake into a new automated rule.

*The full text of this chapter is in the paid edition of the playbook.*
