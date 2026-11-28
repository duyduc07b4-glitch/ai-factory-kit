# Product Standard Checklist

A product counts as "built" only when every box is checked. This is the bar the reference factory applies to every item in its catalog.

## Build

- [ ] **Demand evidence recorded** in the idea bank before building (existing tool's installs, a marketplace gap, comparable download figures — a checked source, not a feeling).
- [ ] **Zero runtime dependencies**, or an exception with a written justification.
- [ ] **Package/product name verified free** on the target registry before building.
- [ ] Core logic separated from the CLI/entry layer, so the logic is unit-testable.
- [ ] Deterministic behavior where the domain allows it (same input → same output, byte-for-byte where applicable).

## Verification

- [ ] **Automated test suite actually run**, with the pass count recorded in the work note (e.g. "17/17 tests"). "Should pass" is not a result.
- [ ] Edge cases from the domain are covered (empty input, boundary values, malformed input, tamper/corruption cases for security tools).
- [ ] For competition entries: graded with the **organizer's official practice kit**, score recorded against the house baseline.
- [ ] Anything that could **not** be executed in the build sandbox is stated plainly in the work note (e.g. an external toolchain that can't run here) — never silently implied as verified.

## Packaging

- [ ] **README in English** to public-repo standard: one-line description with search keywords, a runnable example with real output, feature list, install/usage, license.
- [ ] **MIT LICENSE** file with the owner's name as copyright holder.
- [ ] `package.json` (or equivalent) complete: description, keywords, `bin`/entry points, `repository` field pointing at the public repo.
- [ ] Repo metadata ready for the batch session: description, topics (keyword-rich), license detectable by the host's scanner.

## Handoff

- [ ] Source lives in the catalog folder; the idea bank marks the product **built** with its test count.
- [ ] Product queued for the **next publishing batch** (never published ad hoc).
- [ ] Dashboard entry created/updated: status, features, test count.
