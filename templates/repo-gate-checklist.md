# Repo Gate Checklist

External platforms reject submissions for mechanical reasons before any human or grader looks at the work. Apply this checklist **before the first submission attempt** — in the reference factory, applying it up front turned a three-attempt rejection saga into a first-attempt acceptance.

## Repository gates

- [ ] **License file present and machine-detectable** — use the platform's standard MIT template text verbatim so the host's license scanner identifies it. A missing or unrecognized license is the most common first rejection.
- [ ] **Ownership proof file** — if the platform requires one (e.g. a `.platform/owner.json` naming the receiving wallet/account), it contains exactly the identifier the platform issued, nothing else.
- [ ] **Competition/platform badges** — the live badges the platform specifies are at the **top** of the README, linking to the specific competition/listing page (not the platform homepage).
- [ ] **Repo metadata set** — About/description filled; website field points at the competition/listing URL; topics include the platform's required topic plus topical keywords.
- [ ] **Entry code at the expected location** with the exact file layout the official kit expects (entry point name, input/output file names) — verified by running the kit locally, not by reading the rules once.
- [ ] **Determinism verified** — the entry produces byte-identical output across two runs (graders re-run; nondeterminism reads as cheating or bugs).
- [ ] **Resource limits verified** — runtime and memory measured against the competition's stated budget with headroom.

## Submission discipline

- [ ] Failed checks at the repo stage may count against a **daily submission limit** — fix everything on this list before spending an attempt.
- [ ] Record the submission ID and commit hash returned on acceptance in the work notes.
- [ ] Record the result/grading date the platform announces; the daily report tracks it from there.
- [ ] Claim codes and credentials are retrieved through the platform's official CLI/API with the stored key when needed — never written into reports or repos.
