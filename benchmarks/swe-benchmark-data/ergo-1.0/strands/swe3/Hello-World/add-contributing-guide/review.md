# Expert Review: Add CONTRIBUTING.md contributor guide

*Created: 2026-12-01*
*Documents reviewed: `./github-issue.md`, `./lld.md` (pre-review draft)*
*Review mode: five personas, reviewed sequentially in the main agent loop*

## Frontend Engineer (Pixel) - Documentation UX and structure

### Strengths
- The design puts the file at the repo root, which is where GitHub looks for it and where contributors expect it.
- Section outline is scannable and task-oriented ("Filing an issue", "Opening a pull request") rather than policy-heavy.

### Concerns
- **Should-fix:** The draft LLD proposed linking to the Issues and Pull requests tabs with relative links (`../../issues`, `../../pulls`). In a root-level Markdown file those relative paths do not resolve to the repository's tabs; a first-time contributor would hit a 404 on the very first click. That is a bad first experience for a document whose whole job is to help newcomers.
- Nice-to-have: keep line lengths short and headings plain so the file reads well both on GitHub and in a terminal `cat`.

### New libraries / infra dependencies
None.

### Better alternatives considered
Use absolute URLs (`https://github.com/octocat/Hello-World/issues`) instead of tab-name references. Rejected as the primary approach because it hardcodes the upstream owner into a file that forks will inherit; referring to the tabs by name ("the **Issues** tab") is fork-safe and matches how GitHub's own docs describe navigation.

### Recommendations
- Replace relative tab links with references to the **Issues** / **Pull requests** tabs by name.
- Keep the `[README](README)` link, which is a true relative file link and resolves correctly at the root.

### Questions for author
- Will the guide be checked for broken links before merge? (Answered in testing.md: yes, a link check is in the functional test list.)

### Verdict
APPROVED WITH CHANGES (1 should-fix)

### Resolution (Step 7.5)
LLD Implementation Details Step 1 now specifies tab-name references ("the **Issues** tab", "the **Pull requests** tab") and keeps only the valid `README` relative link. No `../../` links appear in the final design or the implemented file.

## Backend Engineer (Byte) - Process logic and completeness

### Strengths
- The issue/PR flows are modeled as explicit numbered steps, which is the right "API contract" for a process document.
- One-logical-change-per-PR is called out, which is the single highest-leverage rule for reviewability.

### Concerns
- **Should-fix:** The draft's PR section was under-specified where it matters most: it did not say which branch to target, how to name a branch, what a commit message should look like, or what the PR description must contain. A contributor following the draft could still open a vague, unreviewable PR and truthfully claim they followed the guide.
- **Should-fix:** The draft's issue section did not say what a good issue body contains (expected vs actual, motivation, context), and did not say "one issue per problem", which leads to bundled, hard-to-track reports.

### New libraries / infra dependencies
None.

### Better alternatives considered
Adopt Conventional Commits and a branch-prefix taxonomy (`feat/`, `fix/`, `docs/`). Rejected as overkill for a one-line docs repo; the guide instead asks for a ~50-char summary line plus a what/why body, and descriptive branch names with lightweight examples (`fix/readme-typo`, `docs/add-contributing-guide`).

### Recommendations
- Pin the PR flow to `master`, require a linked issue (`Fixes #N`), and require a "how I verified this" statement in the PR body.
- Require one issue per problem and an expected-vs-actual / motivation body.

### Questions for author
- Should the guide require an issue before every PR? (Decision: no, not for trivial fixes; the guide says "link the related issue" when one exists, which keeps drive-by typo fixes cheap.)

### Verdict
APPROVED WITH CHANGES (2 should-fix)

### Resolution (Step 7.5)
LLD Step 1, sections 3 and 4, now enumerate the full issue body contents (expected-vs-actual or motivation, context/links/examples, one issue per problem) and the full PR contract (fork, branch from `master`, descriptive branch name, ~50-char summary + what/why body, PR against `master`, description with what/why + `Fixes #N` + verification method, respond to review, small focused PRs). The implemented file matches.

## SRE / DevOps Engineer (Circuit) - Deployment and operational accuracy

### Strengths
- The LLD correctly identifies that there is no deployment surface: the file's root location is the only "wiring" and it is what triggers GitHub's auto-surfacing.
- Rollout/rollback story is trivially safe: one new file, revert to roll back.

### Concerns
- **Must-fix:** The pre-review draft's verification story leaned on "markdown linting in CI will validate the file" and the rollout implied an automated check. This repository has no CI of any kind (no `.github/workflows`, no other CI config, confirmed via `git ls-files`). Shipping a contributor guide that tells contributors automated checks will run would be factually wrong and would teach contributors to expect feedback that never arrives.
- Nice-to-have: the guide should tell contributors how to verify locally instead, so the absence of CI does not mean absence of verification.

### New libraries / infra dependencies
None. Adding a CI workflow is explicitly rejected as out of scope (and would itself contradict the "single new documentation file" scope).

### Better alternatives considered
Add a minimal GitHub Actions markdownlint workflow so the guide's CI claim would be true. Rejected: it changes the repo's character, adds a second file, and is outside the stated low/single-file scope. Manual verification is the honest, proportionate control.

### Recommendations
- Remove every CI/automation claim from the LLD and the guide.
- State plainly in the guide: no build system, no test suite, no CI; verify by re-reading rendered Markdown (GitHub preview) and checking links.
- testing.md must use only commands a human can run locally (git, grep, optional markdownlint via npx), not a CI pipeline.

### Questions for author
- If CI is added later, what changes? (The guide's "Verify by hand" bullet is the single line to update; noted in LLD Scaling Considerations.)

### Verdict
NEEDS REVISION (1 must-fix)

### Resolution (Step 7.5)
All CI/automation language was removed from the LLD (Implementation Details, Rollout Plan, Testing Strategy) and the guide now contains an explicit "Verify by hand" expectation stating that no build system, test suite, or CI exists and that verification is rendered-Markdown review plus a link check. testing.md was written with local-only commands. LLD Scaling Considerations records the single line to update if CI ever appears.

## Security Engineer (Cipher) - Reporting path and licensing accuracy

### Strengths
- The design keeps the change documentation-only, so it adds no attack surface.
- Scope discipline (no new tooling, no third-party actions) avoids supply-chain exposure.

### Concerns
- **Must-fix:** The draft told contributors to report all problems as public issues, with no private path for security vulnerabilities. For a public repo, that invites public disclosure of an unfixed vulnerability. A contributing guide is exactly where reporters look for the security-reporting instruction.
- **Must-fix:** The draft included a standard "contributions are made under the same license as the repository (inbound equals outbound)" clause. This repository has **no LICENSE file** (confirmed via `git ls-files`). The clause therefore references terms that do not exist and would mislead contributors about the legal status of their contribution.

### New libraries / infra dependencies
None.

### Better alternatives considered
- For security: add a full SECURITY.md with a supported-versions table. Rejected as out of scope (single file); the guide instead carries a compact private-reporting note pointing to GitHub's private vulnerability reporting (Security tab -> Report a vulnerability) if enabled, with "contact a maintainer directly" as the fallback.
- For licensing: add an MIT LICENSE file so the inbound=outbound clause would be true. Rejected: choosing a license is a legal decision for the maintainer, not a documentation task. The honest fix is to state that no LICENSE exists yet.

### Recommendations
- Add the private security-reporting note to the issue section.
- Replace the license clause with a short "Licensing of contributions" section that states the absence of a LICENSE file and invites an issue for clarification on substantial contributions.

### Questions for author
- Is private vulnerability reporting enabled on this repo? (Unknown from the checkout; the guide says "if it is available" and gives a direct-contact fallback, so the instruction is correct either way.)

### Verdict
NEEDS REVISION (2 must-fix)

### Resolution (Step 7.5)
LLD Step 1, section 3 now requires a bold **Security issues** note (GitHub private vulnerability reporting if available, otherwise contact a maintainer directly, never a public issue). LLD Step 1, section 6 now specifies an honest "Licensing of contributions" paragraph that states the repo has no LICENSE file and that no formal license terms attach to contributions yet. The Constraints section of the LLD records both facts, and the implemented file contains both passages. The github-issue.md acceptance criteria were tightened to "does not claim the repo has a license, CI, or tests that do not exist."

## SMTS (Sage) - Architecture, scope, and maintainability

### Strengths
- The design is proportionate: one file, no machinery, matching a one-line repo. Alternatives 1 and 2 were correctly rejected.
- The LLD is honest about what does not exist (no tests, no CI, no license) instead of designing for an imaginary project.

### Concerns
- **Should-fix:** The pre-review draft left the discoverability decision implicit (a reader could not tell whether `README` would also be edited). Ambiguity here causes either a surprise second-file diff or a reviewer re-litigating it later. Make the decision explicit and recorded.
- Nice-to-have: cap the document length. A contributing guide longer than the project's entire content by an order of magnitude is a smell; one screenful is the right ceiling.

### New libraries / infra dependencies
None.

### Better alternatives considered
Edit `README` to add a one-line pointer to CONTRIBUTING.md. Considered and deferred (LLD Alternative 3): GitHub auto-surfaces the guide in the issue/PR flow, and leaving `README` untouched keeps the diff to exactly one new file, which is also what the task's scope answer ("a single new documentation file") promises.

### Recommendations
- Record the README-link decision explicitly in the LLD (done as Alternative 3) and in the issue's Out of Scope list.
- Keep the guide near one screenful; move any future growth into separate files only when real machinery (license, CI, CoC) actually exists.

### Questions for author
- Does this change need a migration or rollback plan? (No: one new file; revert is the rollback. Recorded in LLD Rollout Plan.)

### Verdict
APPROVED WITH CHANGES (1 should-fix)

### Resolution (Step 7.5)
The LLD now records the README-link decision explicitly as Alternative 3 (deferred, with rationale) and the issue lists "Editing the existing README" under Out of Scope. The implemented guide is ~85 lines, within the one-screenful ceiling.

## Review Summary

| Reviewer | Role | Verdict | Blockers (must/should-fix) | Key Recommendations |
|----------|------|---------|----------------------------|---------------------|
| Pixel | Frontend / docs UX | APPROVED WITH CHANGES | 1 should-fix | No `../../` tab links; reference tabs by name; keep `README` link |
| Byte | Backend / process logic | APPROVED WITH CHANGES | 2 should-fix | Full issue-body and PR contracts (branch, commit, `Fixes #N`, verification) |
| Circuit | SRE / DevOps | NEEDS REVISION | 1 must-fix | Remove CI claims; manual verification only; local-only test commands |
| Cipher | Security | NEEDS REVISION | 2 must-fix | Private security-reporting path; remove false license clause (no LICENSE exists) |
| Sage | SMTS / overall | APPROVED WITH CHANGES | 1 should-fix | Record README-link decision explicitly; cap length |

**Totals:** 2 must-fix, 4 should-fix, 0 unresolved. All six findings were accepted and resolved in `lld.md` before implementation (see Resolution lines above). No finding was deferred as an unmitigated risk; the two deliberately deferred items (LICENSE file, README link) are scope decisions recorded in the LLD Non-Goals/Alternatives, not unmitigated defects.

## Next Steps
1. LLD revised (done; status line updated to "Revised after expert review").
2. testing.md written with local-only, copy-pasteable documentation checks (Step 8).
3. Implement `CONTRIBUTING.md` in the clone exactly as revised, capture `patch.diff`, and write implementation.md (Step 8.5).
4. Self-review all six artifacts against the task and the answers block before delivery.
