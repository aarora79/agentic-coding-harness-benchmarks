# Testing Plan: Add a CONTRIBUTING.md Guide

*Created: 2026-12-01*
*Related LLD: `./lld.md`*
*Related Issue: `./github-issue.md`*
*Related Implementation: `./implementation.md`*

## Overview

### Scope of Testing

This plan verifies that the repository gains one accurate, readable `CONTRIBUTING.md` that explains issue filing, pull request submission, and basic contribution expectations. It also verifies that the change stays documentation-only and that `patch.diff` reconstructs exactly the intended new file.

### Prerequisites

- [ ] A checkout of the repository at baseline ref `master`, commit `7fd1a60b01f91b314f59955a4e4d4e80d8edf11d`.
- [ ] `git` is available for patch and file-list checks.
- [ ] A Markdown viewer or GitHub's rendered file view is available for the visual checks.
- [ ] No programming language runtime, package manager, build tool, or test framework is required.

### Shared Variables

Run these checks from the repository checkout after applying the patch. In the benchmark clone, `REPO` is `/tmp/swe-clone-add-contributing-guide/Hello-World`.

```bash
export REPO="/tmp/swe-clone-add-contributing-guide/Hello-World"
export GUIDE="$REPO/CONTRIBUTING.md"
export BASE_SHA="7fd1a60b01f91b314f59955a4e4d4e80d8edf11d"
```

## 1. Functional Tests

### 1.1 File Presence and Required Sections

**Purpose:** Confirm the guide exists at the conventional root path and covers all three requested topics.

```bash
test -f "$GUIDE" && echo "PASS: CONTRIBUTING.md exists"
grep -n '^# Contributing$' "$GUIDE"
grep -n '^## File an issue$' "$GUIDE"
grep -n '^## Open a pull request$' "$GUIDE"
grep -n '^## Basic expectations$' "$GUIDE"
```

**Expected result:** Each command succeeds and the four headings appear once. The file is at the repository root, not in a subdirectory.

**Negative case:** Confirm there is no duplicate or alternate guide such as `docs/CONTRIBUTING.md` in this change.

```bash
test "$(git -C "$REPO" diff --name-only "$BASE_SHA" | grep -c 'CONTRIBUTING\.md')" -eq 1 && echo "PASS: one guide changed"
```

### 1.2 Issue-Filing Guidance

**Purpose:** Verify that a contributor can learn how to file a useful issue.

Check the rendered guide and confirm all of the following are present:

- Search existing issues before creating a new one.
- Add context to an existing issue rather than filing a duplicate.
- Use a clear, specific title.
- Explain the problem or suggestion and why it matters.
- For a bug, provide observed behavior, expected behavior, reproduction steps, and relevant examples or error messages.
- Keep one topic per issue.

**Expected result:** Every item is explicitly covered in the `File an issue` section. The guide does not require an issue form or label that the repository does not define.

### 1.3 Pull-Request Guidance

**Purpose:** Verify that a contributor can propose a change through a focused pull request.

Check the rendered guide and confirm all of the following are present:

- Fork the repository and create a branch.
- Make one focused change.
- Review the diff and exclude unrelated files.
- Open a pull request with a clear title and a short what/why description.
- Link a related issue when one exists.
- Describe verification honestly and do not claim checks that were not run.
- Respond to review feedback and keep discussion with the pull request.

**Expected result:** Every item is explicitly covered in the `Open a pull request` section. No nonexistent CI job, package command, or merge automation is named.

### 1.4 Basic Contribution Expectations

**Purpose:** Verify that the guide sets lightweight expectations beyond the mechanics of opening an issue or pull request.

Confirm the `Basic expectations` section asks contributors to:

- Be respectful and constructive.
- Keep issues and pull requests focused.
- Supply enough context for others to evaluate the contribution.
- Avoid unrelated changes.
- Be honest about testing or verification.
- Discuss any proposed new workflow before assuming a toolchain.

**Expected result:** All six expectations are present, concise, and understandable without prior project knowledge.

## 2. Backwards Compatibility Tests

### 2.1 Existing Repository Content

**Purpose:** The new guide must not alter the existing project content.

```bash
test "$(cat "$REPO/README")" = "Hello World!" && echo "PASS: README unchanged"
git -C "$REPO" diff --exit-code "$BASE_SHA" -- README && echo "PASS: no README diff"
```

**Expected result:** Both checks pass. The README remains the original one-line file.

### 2.2 No Tooling or Process Regression

**Purpose:** A documentation-only repository must not acquire implied build, test, or runtime requirements.

```bash
git -C "$REPO" diff --name-only "$BASE_SHA"
```

**Expected result:** The only changed path is `CONTRIBUTING.md`. There is no `package.json`, `pyproject.toml`, `Makefile`, CI workflow, test file, source file, or configuration change.

## 3. UX Tests

### 3.1 New Contributor Walkthrough

**Purpose:** Confirm that a first-time contributor can use the document without asking where to start.

1. Open `CONTRIBUTING.md` in GitHub's rendered view.
2. Start at the top and read through once without using another project document.
3. Confirm the welcome text explains that issues, suggestions, and documentation improvements are welcome.
4. Follow the issue section as if reporting a bug. Confirm the requested details are clear and no project-specific jargon is required.
5. Follow the pull request section as if proposing a small documentation change. Confirm the sequence is understandable and the review expectations are clear.

**Expected result:** A new contributor can explain where to report a problem, what to include, how to propose a change, and what behavior is expected. The guide does not send the reader to a nonexistent local file or tool.

### 3.2 Returning Contributor Scan

**Purpose:** Confirm that a returning contributor can quickly find a specific rule.

1. Scan only the level-two headings.
2. Open the section relevant to an issue or pull request.
3. Confirm the requested details are expressed as short bullets or numbered steps.

**Expected result:** The three main sections are easy to locate, and the reader does not need to parse a long introductory policy section.

### 3.3 Markdown Readability

**Purpose:** Catch formatting problems that would make the guide hard to consume.

Check that:

- There is one level-one title.
- The three main sections use level-two headings.
- Lists are consistently formatted and render as lists.
- Numbered pull request steps appear in the intended order.
- No raw HTML, image, badge, or complex table is required to understand the guide.
- No emoji or decorative formatting is present.

**Expected result:** The file renders cleanly on GitHub and remains readable as plain text.

## 4. Deployment Surface Tests

### 4.1 Docker Wiring

**Not Applicable** - The repository has no Dockerfile or container configuration, and this change adds no runtime or environment setting.

### 4.2 Terraform / ECS Wiring

**Not Applicable** - The repository has no Terraform, ECS, or other infrastructure configuration. No deployment variable changes are needed.

### 4.3 Helm / EKS Wiring

**Not Applicable** - The repository has no Helm chart or Kubernetes configuration. No values or templates change.

### 4.4 Deploy and Verify

**Not Applicable** - GitHub renders the new file directly from the repository. There is no build or deployment pipeline. Applying the patch to a checkout and viewing `CONTRIBUTING.md` is the complete delivery check.

### 4.5 Rollback Verification

**Not Applicable** - There is no deployed service to roll back. Reverting the one-file commit would remove the guide without affecting runtime behavior.

## 5. End-to-End API Tests

**Not Applicable** - The change adds no API, CLI, service, or multi-step software workflow. The contributor walkthrough in Section 3.1 is the end-to-end documentation scenario.

## 6. Patch Integrity Tests

### 6.1 Patch Applies to the Baseline

**Purpose:** Ensure a reviewer can reconstruct the change on a clean checkout.

```bash
export PATCH="/home/ubuntu/repos/agentic-coding-harness-benchmarks/benchmarks/swe-benchmark-data/ergo-1.0/omp/swe3/Hello-World/add-contributing-guide/patch.diff"
test -s "$PATCH" && echo "PASS: patch is non-empty"
git -C "$REPO" apply --check "$PATCH" && echo "PASS: patch applies cleanly"
```

**Expected result:** Both checks pass. If the patch has already been applied in the working clone, run `git apply --check --reverse` to confirm the recorded diff matches the current file, or apply the patch to a fresh checkout at the baseline in a temporary directory.

### 6.2 Patch Scope and Content

**Purpose:** Ensure the patch contains only the intended documentation file.

```bash
git -C "$REPO" diff --stat "$BASE_SHA"
git -C "$REPO" diff --summary "$BASE_SHA"
git -C "$REPO" diff --numstat "$BASE_SHA"
```

**Expected result:** One file, `CONTRIBUTING.md`, is added. It is a regular text file. `README` and all other tracked content are unchanged.

### 6.3 Scope Accuracy Review

**Purpose:** Ensure the guide does not invent project policy or tooling.

Review the final file and confirm it does not claim any of the following exist:

- A build command, test suite, linter, formatter, or CI check.
- A package manager, language version, framework, or runtime.
- A code of conduct, security policy, support channel, release schedule, or maintainer response SLA.
- Issue labels, issue forms, or pull request templates that are not in the baseline repository.

**Expected result:** None of those claims appears. The guide explicitly notes that no build or test workflow is currently documented.

## 7. Test Execution Checklist

- [ ] Section 1.1 confirms the root file and all required headings.
- [ ] Section 1.2 confirms complete issue-filing guidance.
- [ ] Section 1.3 confirms complete pull-request guidance.
- [ ] Section 1.4 confirms the basic contribution expectations.
- [ ] Section 2 confirms the README and all non-guide content remain unchanged.
- [ ] Section 3.1 completes the new-contributor walkthrough.
- [ ] Section 3.2 completes the returning-contributor scan.
- [ ] Section 3.3 confirms clean Markdown rendering and plain-text readability.
- [ ] Section 4 is reviewed and each deployment subsection is marked Not Applicable with a valid reason.
- [ ] Section 5 is reviewed and marked Not Applicable with a valid reason.
- [ ] Section 6 confirms the patch is non-empty, applies to the baseline, and contains only `CONTRIBUTING.md`.
- [ ] Section 6.3 confirms the guide does not invent tooling or project policy.
- [ ] No unit, integration, build, or application test command is run, because none exists in this documentation-only repository.
