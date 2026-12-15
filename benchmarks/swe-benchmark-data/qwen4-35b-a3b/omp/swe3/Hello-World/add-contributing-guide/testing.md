# Testing Plan: CONTRIBUTING.md for Hello-World

*Created: 2026-12-15*
*Related LLD: `./lld.md`*
*Related Issue: `./github-issue.md`*

## Overview

### Scope of Testing
This is a documentation-only change: one new Markdown file at the
repository root. Testing verifies the file exists in the right place,
contains the required sections, states nothing false about the repository,
and renders correctly on GitHub. There is no code, build system, or test
suite in this repository, so all checks are structural and manual.

### Prerequisites
- [ ] A checkout of the repository at `master`.
- [ ] The change applied (or the branch containing it checked out).
- [ ] (Optional, for the render check) A GitHub account with the fork or
  the repository page accessible.

### Shared Variables
```bash
export REPO=/path/to/Hello-World   # repository root
```

## 1. Functional Tests

### 1.1 File existence and name

**Not applicable** for HTTP/CLI endpoints - no endpoints or commands exist.
The functional equivalent is the file checks below.

```bash
test -f "$REPO/CONTRIBUTING.md" && echo "PASS: file exists at repo root"
```

Expected: the command prints `PASS: file exists at repo root`. A file
named `contributing.md` or `CONTRIBUTING.markdown`, or one placed in a
subdirectory, FAILS this check because GitHub only auto-surfaces the exact
root-level `CONTRIBUTING.md`.

### 1.2 Required content sections

Each acceptance-criteria topic must be present as a heading or explicit
content:

```bash
grep -qi "filing an issue" "$REPO/CONTRIBUTING.md"     && echo "PASS: issue section"
grep -qi "pull request" "$REPO/CONTRIBUTING.md"       && echo "PASS: PR section"
grep -qi "expectations" "$REPO/CONTRIBUTING.md"       && echo "PASS: expectations section"
grep -q  "https://github.com/octocat/Hello-World/issues" "$REPO/CONTRIBUTING.md" && echo "PASS: tracker URL"
```

Expected: all four checks print PASS. A missing section or a wrong tracker
URL fails.

### 1.3 Review findings are honored

```bash
grep -qi "default branch" "$REPO/CONTRIBUTING.md" && ! grep -qw "master" "$REPO/CONTRIBUTING.md" && echo "PASS: no hard-coded branch"
grep -qi "sensitive" "$REPO/CONTRIBUTING.md"      && echo "PASS: sensitive-data note"
grep -qi "sandbox" "$REPO/CONTRIBUTING.md"        && echo "PASS: repo context line"
```

Expected: all three print PASS (per the Step 7.5 resolutions in
`review.md`).

### 1.4 Markdown structural sanity

```bash
head -1 "$REPO/CONTRIBUTING.md" | grep -q "^# " && echo "PASS: single H1 title"
grep -c '^# ' "$REPO/CONTRIBUTING.md"            # must print 1
awk 'NF' "$REPO/CONTRIBUTING.md" | wc -l         # nonblank lines; expect roughly 20-40
```

Expected: exactly one `# ` top-level heading; a nonblank line count in the
20-40 range confirms the document stayed short (word budget 150-250).

## 2. Backwards Compatibility Tests

**Not applicable** - the change adds a new file and modifies nothing. The
existing `README` is untouched:

```bash
git -C "$REPO" diff --stat master -- README   # must be empty
git -C "$REPO" status --porcelain             # only ?? CONTRIBUTING.md (or the new commit touching only that file)
```

Expected: `README` byte-identical; the diff against `master` touches
exactly one file, `CONTRIBUTING.md`.

## 3. UX Tests

Manual read-through with the rendered document:

1. Open `CONTRIBUTING.md` in a Markdown renderer (or push the branch and
   view it on GitHub). Confirm headings render as headings and the ordered
   list in "Opening a pull request" renders as numbers 1-5.
2. Click or copy the issue-tracker URL and confirm it resolves to this
   repository's issue page, not another project.
3. Read the document as a first-time contributor: the intro should tell
   you what the repository is, the issue section should tell you where and
   how to report, the PR section should give copy-pasteable steps, and the
   expectations section should be skimmable.
4. Confirm there are no dead ends: every action the document suggests
   (file an issue, open a PR) is possible on this repository.

## 4. Deployment Surface Tests

**Not applicable** - no configuration parameters, no Docker, no Terraform,
no Helm, no CI surfaces exist or are added.

## 5. End-to-End API Tests

**Not applicable** - no APIs or multi-service workflows. The end-to-end
equivalent is the GitHub render check in Section 3, step 1, plus the
post-merge check that GitHub's repository page shows the contributing
link (Circuit's acceptance signal).

## 6. Test Execution Checklist

- [ ] Section 1 (Functional) file and content checks pass
- [ ] Section 2 (Backwards Compat) verified: only `CONTRIBUTING.md` added
- [ ] Section 3 (UX) manual read-through done
- [ ] Section 4 (Deployment) marked Not Applicable
- [ ] Section 5 (E2E) marked Not Applicable
- [ ] No unit or integration tests added (none exist; documentation-only
  change)
- [ ] `git diff` against `master` shows exactly one new file
