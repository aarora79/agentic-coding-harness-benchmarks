# Testing Plan: Add CONTRIBUTING.md contributor guide

*Created: 2026-12-01*
*Related LLD: `./lld.md`*
*Related Issue: `./github-issue.md`*

## Overview

### Scope of Testing
This change adds one Markdown file (`CONTRIBUTING.md`) to a repository that has no code, no build system, no test suite, and no CI. "Testing" therefore means documentation verification: the file exists in the right place, contains every required section, renders as valid Markdown, has no broken links, and reads correctly to a first-time contributor. There is nothing to unit test and no service to exercise.

### Prerequisites
- [ ] A checkout of the repo with the change applied (either the working clone, or a fresh clone with `patch.diff` applied per `implementation.md`).
- [ ] `git` and `grep` available (standard on any dev machine).
- [ ] A Markdown previewer for the render checks: GitHub's web preview (push the branch to a fork and open the file, or use the PR "Files changed" preview) is sufficient. Optionally, Node.js for a one-off `markdownlint` run; the repo itself has no Node tooling and none is added.

### Shared Variables
```bash
export REPO="/tmp/swe-clone-add-contributing-guide/Hello-World"   # or your checkout path
cd "$REPO"
```

## 1. Functional Tests

### 1.1 File presence and location
The guide must live at the repo root with the exact GitHub-recognized name.

```bash
cd "$REPO"
test -f CONTRIBUTING.md && echo "PASS: CONTRIBUTING.md exists at repo root"
git status --porcelain
# Expected: only the new file, e.g. "?? CONTRIBUTING.md" (or "A  CONTRIBUTING.md" if staged).
# Any other path in the output is a FAIL: the change must be a single new file.
```

### 1.2 Required sections present
Each acceptance criterion from `github-issue.md` maps to a grep.

```bash
cd "$REPO"
grep -n '^# Contributing to Hello-World' CONTRIBUTING.md   # title
grep -n '^## Filing an issue'           CONTRIBUTING.md
grep -n '^## Opening a pull request'    CONTRIBUTING.md
grep -n '^## Basic expectations'        CONTRIBUTING.md
grep -n 'Issues'                        CONTRIBUTING.md | grep -i 'new issue'   # where to file
grep -n 'expected'                      CONTRIBUTING.md   # expected-vs-actual guidance
grep -n -i 'one issue per problem'      CONTRIBUTING.md
grep -n 'master'                        CONTRIBUTING.md   # branch/PR target
grep -n 'Fixes #'                       CONTRIBUTING.md   # issue linking from PR
grep -n -i 'security'                   CONTRIBUTING.md   # private reporting path
grep -n -i 'private vulnerability reporting' CONTRIBUTING.md
grep -n -i 'no LICENSE file'            CONTRIBUTING.md   # honest licensing note
grep -n -i 'no build system'            CONTRIBUTING.md   # honest no-CI note
# Expected: every command prints at least one matching line. A silent grep is a FAIL.
```

### 1.3 Negative checks (claims that must NOT appear)
The guide must not invent machinery the repo does not have.

```bash
cd "$REPO"
! grep -n -i 'CI will'          CONTRIBUTING.md && echo "PASS: no CI promise"
! grep -n -i 'npm test\|pytest\|make test\|run the tests' CONTRIBUTING.md && echo "PASS: no test-command claims"
! grep -n    '../../issues\|../../pulls' CONTRIBUTING.md && echo "PASS: no fragile relative tab links"
! grep -n -i 'licensed under the same license\|Apache\|MIT License' CONTRIBUTING.md && echo "PASS: no false license claim"
# Expected: all four PASS lines. Any match is a FAIL (see review.md findings).
```

### 1.4 Markdown validity
```bash
cd "$REPO"
git add -A && git diff --cached --check && echo "PASS: no whitespace errors"
# Optional, requires Node.js, does not add anything to the repo:
npx --yes markdownlint-cli CONTRIBUTING.md && echo "PASS: markdownlint clean"
# If markdownlint is unavailable, use GitHub's preview instead (section 3.1).
```

### 1.5 Link check
```bash
cd "$REPO"
grep -o ']([^)]*)' CONTRIBUTING.md
# Expected: the only inline link target is "README" (e.g. "[README](README)").
# Manually confirm README resolves: it is a tracked file at the repo root.
git ls-files | grep -x 'README' && echo "PASS: README link target exists"
```

## 2. Backwards Compatibility Tests
**Not Applicable in the runtime sense** - no existing endpoint, schema, CLI command, default, or model is touched; the patch adds exactly one new untracked file and modifies nothing. The documentation-equivalent check is that the existing `README` is byte-for-byte unchanged:

```bash
cd "$REPO"
git diff --stat HEAD -- README; test ! -s <(git diff HEAD -- README) && echo "PASS: README untouched"
# Expected: no diff output for README.
```

## 3. UX Tests

### 3.1 Rendered-output review (GitHub preview)
1. Push the branch to a fork (or open the PR) and view `CONTRIBUTING.md` in GitHub's rendered preview.
2. Confirm: the title renders as a single H1; the six H2 sections render in order (Before you start, Filing an issue, Opening a pull request, Basic expectations, Licensing of contributions, Questions); numbered steps render as ordered lists; the `README` link is clickable and lands on the README; bold labels (**Security issues**, **Match the existing style**, etc.) render correctly; no raw Markdown syntax is visible.
3. Expected: the document is readable on one screen without horizontal scrolling at the default GitHub content width.

### 3.2 First-time-contributor read-through
Hand the rendered file to someone who has never seen the repo (or read it as if you were them) and confirm they can answer, without asking anyone:
- Where do I file an issue, and what should the body contain?
- How do I report a security problem privately?
- Which branch do I branch from and target with my PR?
- What must my PR description contain?
- Do I need to run tests or a build? (Expected answer: no, none exist; verify by rendering the Markdown.)
- Is my contribution under a license? (Expected answer: the repo has no LICENSE file yet; ask via an issue if it matters.)

Pass criteria: all six questions are answerable from the file alone, and the reader describes the tone as welcoming and the length as short.

### 3.3 Error-message / edge-path clarity
- The security note must make it unambiguous that a public issue is the wrong channel for a vulnerability.
- The licensing note must not read as legal advice or as a claim that a license exists; it must read as "no license yet, ask first."

## 4. Deployment Surface Tests
**Not Applicable** - this change has no configuration parameters and touches no Docker, Terraform/ECS, Helm, or other deployment surface. The only "deployment" is merging the PR, after which GitHub auto-surfaces the guide; the post-merge check is:

### 4.4 Deploy and verify (post-merge, manual)
1. Merge the PR to `master`.
2. Open the repo's New Issue page and the New PR page; confirm GitHub shows the "contributing guidelines" link to `CONTRIBUTING.md`.
3. No rollback procedure beyond `git revert` of the single-file commit.

## 5. End-to-End API Tests
**Not Applicable** - there are no APIs or services. The end-to-end equivalent is the full contributor journey, verified manually:

### 5.1 Contributor journey (manual E2E)
1. As a new contributor, read `CONTRIBUTING.md` only.
2. File a test issue following section "Filing an issue" (title, expected-vs-actual, one problem). Confirm the issue reads cleanly to a maintainer.
3. Fork, create a descriptively named branch from `master`, make a one-line docs change, write the commit message per the guide, and open a PR against `master` with `Fixes #<issue>` and a verification note.
4. As maintainer, confirm the PR is reviewable without asking the contributor for missing basics; close/delete the test issue and PR afterward.

Pass criteria: no step requires knowledge that is absent from the guide.

## 6. Test Execution Checklist
- [ ] Section 1.1 (file presence/location) passes
- [ ] Section 1.2 (all required sections found) passes
- [ ] Section 1.3 (no false CI/test/license/relative-link claims) passes
- [ ] Section 1.4 (whitespace + optional markdownlint) passes
- [ ] Section 1.5 (link targets resolve) passes
- [ ] Section 2 (README unchanged) verified
- [ ] Section 3 (rendered UX + first-time-reader) verified
- [ ] Section 4 (post-merge auto-surfacing) verified or marked Not Applicable pre-merge
- [ ] Section 5 (contributor journey) verified
- [ ] Unit tests added under `tests/unit/` - **Not Applicable**: the repo has no test suite and the change is documentation-only
- [ ] Integration tests added under `tests/integration/` - **Not Applicable**: same reason
- [ ] `uv run pytest tests/` passes - **Not Applicable**: no Python, no `uv`, no tests exist in this repo
