# AI Factory Kit

**Run a small software factory with AI agents: scheduled production cycles that build, measure, improve, and ship real products — while you keep the keys to money, accounts, and legal decisions.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Most "AI builds my business" setups are a demo: an agent writes some code once, someone screenshots it, and nothing ever ships or improves. This kit is the opposite. It is the **operating system of a factory that is running right now** — generalized into a playbook, prompt templates, and a working software template so you can run your own version.

## The honest difference

This kit was not written from theory. It was distilled from a live system that, at the time of packaging:

- runs autonomous production cycles every few hours, around the clock;
- has built a catalog of a dozen small software products, each with automated tests actually run and counted;
- improves its own products in a measured loop — a change is kept **only** when tests/benchmarks after the change are at least as good as before, with the before/after numbers recorded;
- enters escrowed, machine-graded competitions and has real submissions accepted and graded;
- publishes products in batched, single-sign-in sessions instead of interrupting the owner for every login;
- reports to its owner once a day (progress, metrics, tomorrow's plan) and maintains a public dashboard.

What you get here is that system's design, with all personal data removed and every workflow turned into a reusable template.

## What's inside

| Part | What it is |
|---|---|
| [`PLAYBOOK.md`](PLAYBOOK.md) | The full operating manual: factory architecture, quality gates, batched publishing, distribution system, reporting rhythm, and the hard boundaries that keep an autonomous system safe. |
| [`software-factory-template/`](software-factory-template/) | A working TypeScript starter where AI-written code is fenced in by machine-enforced rules (ESLint, strict types, dependency-cruiser layer boundaries, tests, CI, evidence-based PRs) plus a sample 3-agent team. Run `npm ci && npm run check` — it is green out of the box. |
| [`templates/work-cycle-prompt.md`](templates/work-cycle-prompt.md) | The prompt that drives one production shift: read state, scan opportunities, improve one product, build the next one, update the dashboard. |
| [`templates/daily-report-template.md`](templates/daily-report-template.md) | The evening report format: done today / waiting / tomorrow's plan / product metrics / product development. |
| [`templates/product-standard-checklist.md`](templates/product-standard-checklist.md) | The bar every product in the catalog must clear before it counts as "built". |
| [`templates/repo-gate-checklist.md`](templates/repo-gate-checklist.md) | The checklist a repository must pass before an external platform accepts a submission (license detection, ownership proof, badges, metadata). |
| [`templates/distribution-queue.md`](templates/distribution-queue.md) | The distribution work queue: what agents prepare locally vs. what ships in the batched sign-in session. |

## Who this is for

- Developers who want AI agents to produce a **growing catalog of small, real products** instead of one-off demos.
- Solo builders who can give a system a few decisions up front (boundaries, accounts, approvals) and want it to run without daily babysitting.
- Anyone evaluating "autonomous agent" claims who wants to see the unglamorous parts that make it work: gates, measurements, queues, and reports.

## Quick start

1. **Read the playbook** — [`PLAYBOOK.md`](PLAYBOOK.md), especially the hard boundaries in §7. Decide yours before anything runs.
2. **Set up the software template** — copy `software-factory-template/` into your first product repo, run `npm ci && npm run check`, and adapt the layers to your domain.
3. **Create your idea bank** — a ranked list of product ideas, each with demand evidence (see Playbook §3). No evidence, no build.
4. **Schedule the work cycle** — use `templates/work-cycle-prompt.md` as the recurring agent prompt (every few hours is a good cadence).
5. **Schedule the daily report** — use `templates/daily-report-template.md` so a human reads one summary per day, not a stream of agent chatter.
6. **Batch your publishing** — prepare everything locally; publish in one signed-in session per batch (Playbook §5).

## What this kit is not

- It does not promise revenue. The factory it came from treats income as a long accumulation game: real costs are near zero, first results take weeks to months, and every claim in its reports is tied to a number that was actually measured.
- It does not bypass platform rules, human approvals for money/accounts, or legal obligations. The boundaries are the point.

## License

MIT — see [LICENSE](LICENSE).
