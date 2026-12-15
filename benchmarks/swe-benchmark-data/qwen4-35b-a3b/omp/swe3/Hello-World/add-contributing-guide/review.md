# Expert Review: CONTRIBUTING.md for Hello-World

*Created: 2026-12-15*
*Related LLD: `./lld.md`*
*Related Issue: `./github-issue.md`*

## Frontend Engineer (Pixel)

There is no UI in this repository, so this review covers the rendered
document surface only.

**Strengths**
- Plain GitHub-Flavored Markdown with ATX headings renders correctly on
  GitHub without custom CSS or tooling.
- The document is short enough to read in one sitting, which is the right
  call for a sandbox repository.

**Concerns**
- The content draft in the LLD uses numbered lists for the PR steps but
  bullets elsewhere; that is fine, but the "Filing an issue" section should
  stay bullets so both sections scan the same way.

**New libraries / infra dependencies:** None.

**Better alternatives considered:** None.

**Recommendations**
- Keep the link to the issue tracker as a bare URL or a Markdown link that
  renders on GitHub; do not use relative links, since the file is rendered
  standalone.

**Questions for author:** None.

**Verdict:** APPROVED

## Backend Engineer (Byte)

**Strengths**
- The change is correctly scoped: one new file, zero modifications, no code
  paths touched, so there is no regression surface at all.
- The LLD's content design keeps every factual claim tied to what actually
  exists in the repository (no promised test suite, no CI).

**Concerns**
- The PR steps say "open a pull request against `master`". That matches the
  current default branch, but branch names drift. A guide that hard-codes
  the branch name can go stale silently.

**New libraries / infra dependencies:** None.

**Better alternatives considered:** None.

**Recommendations**
- Either drop the branch name from the instructions or phrase it as "the
  default branch", so the guide does not rot when the default branch is
  renamed.

**Questions for author:** Is pinning `master` deliberate? (Answer: it is
the current default branch, but "the default branch" ages better.)

**Verdict:** APPROVED WITH CHANGES

## SRE/DevOps Engineer (Circuit)

**Strengths**
- Nothing is deployed, no config changes, no runtime added. Rollback is a
  file deletion.

**Concerns**
- None material. The only operational risk is a stale URL if the repository
  ever moves, which is true of every document that links its own tracker.

**New libraries / infra dependencies:** None.

**Better alternatives considered:** None.

**Recommendations**
- Verify the rendered file on GitHub after merge (GitHub's contributing
  prompt is the acceptance signal that the filename and location are
  right).

**Questions for author:** None.

**Verdict:** APPROVED

## Security Engineer (Cipher)

**Strengths**
- The document adds no code, no secrets, no input handling, and no
  executables.

**Concerns**
- **C-1 (should fix):** The guide instructs contributors to link to and
  open issues on the upstream tracker. If the URL ever drifts from the
  actual repository, contributors would file reports against the wrong
  project - a mild information-disclosure vector if the wrong tracker
  accepts untrusted content. The URL must exactly match the repository
  remote.
- **C-2 (optional):** The guide should not invite contributors to paste
  credentials or personal data into issues; a one-line reminder is cheap
  insurance.

**New libraries / infra dependencies:** None.

**Better alternatives considered:** None.

**Recommendations**
- Use the repository's own URL, `https://github.com/octocat/Hello-World`,
  exactly as configured in the git remote, and verify it during
  implementation.
- Add a one-line note not to include sensitive information in issues or
  pull requests.

**Questions for author:** None.

**Verdict:** APPROVED WITH CHANGES

## SMTS (Overall) (Sage)

**Strengths**
- The design is proportionate to the task: no over-engineering, no
  speculative sections, and the non-goals explicitly fence out scope creep
  (no CoC, no templates, no README rename).
- The implementation plan is concrete enough to execute verbatim.

**Concerns**
- The draft content references `master` twice (LLD content block and PR
  step), tying the document to one branch name - same issue Byte raised.
- The document should state what the repository is (a minimal sandbox) in
  one clause, so a first-time reader is not confused about what they are
  contributing to. Given the repo contains only "Hello World!", that
  context prevents mismatched expectations.

**New libraries / infra dependencies:** None.

**Better alternatives considered:** None.

**Recommendations**
- Fix the branch-name references, add the one-line repository context, and
  add the sensitive-information reminder from Cipher. These are small text
  edits, not structural changes.

**Questions for author:** None.

**Verdict:** APPROVED WITH CHANGES

## Review Summary

| Reviewer | Role | Verdict | Blockers |
|----------|------|---------|----------|
| Pixel | Frontend | APPROVED | 0 |
| Byte | Backend | APPROVED WITH CHANGES | 1 (branch name hard-coding) |
| Circuit | SRE/DevOps | APPROVED | 0 |
| Cipher | Security | APPROVED WITH CHANGES | 2 (URL accuracy; sensitive-data note) |
| Sage | SMTS | APPROVED WITH CHANGES | 1 (repo context line; overlaps branch fix) |

## Next Steps

Blocking / should-fix items collected for the Step 7.5 revision loop:

1. Replace hard-coded `master` references with "the default branch"
   (Byte, Sage).
2. Verify the issue-tracker URL exactly matches the git remote during
   implementation (Cipher C-1).
3. Add a one-line reminder not to post sensitive information in issues or
   pull requests (Cipher C-2).
4. Add one clause of repository context in the intro so readers know what
   they are contributing to (Sage).

No NEEDS REVISION verdicts; no critical findings.

## Resolutions (Step 7.5 - LLD revised before implementation)

All four blocking / should-fix items were folded back into `lld.md` before
any code was written:

1. **Byte / Sage - hard-coded branch name:** resolved. The revised LLD
   content design and draft now say "open a pull request against the
   default branch"; the word `master` appears nowhere in the document
   content.
2. **Cipher C-1 - issue-tracker URL accuracy:** resolved. The LLD now
   requires the URL to match the git remote exactly; implementation
   verified `git remote -v` reports
   `https://github.com/octocat/Hello-World`, which matches the URL in the
   draft.
3. **Cipher C-2 - sensitive-data note:** resolved. A "Do not post
   passwords, tokens, or other sensitive information" bullet was added to
   the Filing an issue section of the draft.
4. **Sage - repository context line:** resolved. The intro now states the
   repository is a minimal sandbox project.

The LLD was re-checked against the clone after revision (remote URL and
file list confirmed unchanged). Implementation in Step 8.5 realizes the
revised LLD.
