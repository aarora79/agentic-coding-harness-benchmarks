# GitHub Issue: Add a CONTRIBUTING.md contributor guide

## Title
Add CONTRIBUTING.md explaining how to file issues, open pull requests, and what a contribution should look like

## Labels
- documentation
- enhancement
- good first issue

## Description

### Problem Statement
This repository currently contains only a `README` file. There is no guidance anywhere telling a would-be contributor how to report a problem, how to propose a change, or what the maintainers expect from a contribution. New and returning open-source contributors have no standard place to look, so they either guess (producing low-quality issues and pull requests) or give up. `CONTRIBUTING.md` is the conventional, GitHub-recognized location for this guidance, and GitHub automatically surfaces it in the issue/PR flow once it exists at the repo root.

### Proposed Solution
Add a single new file, `CONTRIBUTING.md`, at the repository root. It is a documentation-only change: no code, build system, tests, or configuration are involved. The guide is intentionally short and covers:

1. How to file an issue (where to go, what a good title/description contains, one issue per problem, and a private path for security reports).
2. How to open a pull request (fork, branch from `master`, one focused change, clear commit message, link the issue, describe verification, respond to review).
3. Basic expectations for a contribution (match the existing minimal Markdown style, keep changes relevant, verify rendered Markdown by hand because the repo has no build/test/CI, be patient with volunteer maintainers, and an honest note that the repo has no LICENSE file yet).

### User Stories
- As a new contributor, I want to read a short CONTRIBUTING.md so that I can file a well-formed issue without guessing what maintainers need.
- As a returning contributor, I want documented PR conventions (branching, commit messages, scope) so that my pull request is easy to review and merge.
- As a maintainer, I want a single canonical guide to point contributors to, so that I spend less time re-explaining the same expectations.
- As a security-conscious contributor, I want to know how to report a vulnerability privately so that I do not disclose it in a public issue.

### Acceptance Criteria
- [ ] A file named `CONTRIBUTING.md` exists at the repository root.
- [ ] It explains how to file an issue, including a descriptive title, expected-vs-actual context for bugs, and one issue per problem.
- [ ] It includes a private reporting path for security vulnerabilities instead of a public issue.
- [ ] It explains how to open a pull request: fork, branch from `master`, focused change, clear commit message, link the related issue, describe how the change was verified, respond to review.
- [ ] It states basic contribution expectations: match existing style, keep changes relevant, verify rendered Markdown manually (no build/test/CI exists), be respectful and patient.
- [ ] It does not claim the repo has a license, CI, or tests that do not exist.
- [ ] It is short (roughly one screenful), renders as valid Markdown, and is consistent with the existing one-line `README`.

### Out of Scope
- Adding a LICENSE file (the guide notes its absence honestly; adding one is a separate decision for the maintainer).
- Adding a CODE_OF_CONDUCT.md, issue templates, PR templates, or a SECURITY.md.
- Adding CI, linting, or any build/test tooling.
- Editing the existing `README` (GitHub auto-surfaces CONTRIBUTING.md in the issue/PR flow, which is sufficient discoverability for a repo this size).
- Any code change of any kind.

### Dependencies
- None. This change uses only the repository's existing content (the `README`).

### Related Issues
- None known. Upstream is `octocat/Hello-World`; no tracking issue was provided for this benchmark task.
