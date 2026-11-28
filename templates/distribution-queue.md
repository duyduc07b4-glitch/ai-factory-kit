# Distribution Queue

The working queue for distribution tasks, split by *who can do them*. Local preparation happens inside production shifts; anything needing a signed-in session waits for the batch. Account-creation items stay parked until the owner chooses to do the one-time setup session — do not re-propose them unprompted.

## For the batch session (existing code-host account)

- [ ] Create the profile/showcase repo (`<account>/<account>`) from the prepared profile README — the storefront for the whole catalog.
- [ ] Add the cross-link footer ("More tools from the same toolbox") to every published product README — remove the product's own line from its own footer.
- [ ] Tag release `v0.1.0` for the flagship products first.
- [ ] Open PRs to curated lists that have **no star/age gate** (data-driven CLI lists, action lists) using the pre-written submission lines.
- [ ] Read the traffic/insights pages for every product repo and record views/clones into the metrics file (owner-only data; refresh the snapshot each batch).
- [ ] Publish prepared packages to the code host's own package registry as the interim channel (scoped names + registry config prepared locally; if the host demands extra owner verification for a token, record it and wait — never force it).

## Local preparation (agents, inside shifts)

- [ ] Add the `repository` field to every package's manifest, pointing at its public repo — groundwork for registry publishing day.
- [ ] Draft release notes for each flagship product.
- [ ] Prepare scoped-name + registry publish configuration in a separate publish copy, without disturbing the public repos' READMEs or layout.
- [ ] Draft the rotating weekly article (real terminal output, cross-link footer) for the current flagship product.
- [ ] Check curated-list eligibility (age/star gates) and keep submission lines ready for the day a gate opens.

## Parked (needs the owner's one-time setup session)

- [ ] Registry (npm or equivalent) publishing for all packages — needs an owner-created account + a scoped token stored in the secure vault.
- [ ] Article platforms (dev blogs / regional dev communities) — needs owner "sign in with code-host account" + API key or linked content repo.
- [ ] Marketplace listing for any GitHub-Action product — needs the owner to accept the marketplace developer agreement once.
- [ ] Launch platforms that require a fresh sign-in on a new service — one owner click each, proposed individually when their turn comes.
