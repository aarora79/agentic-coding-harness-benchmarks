# GitHub Issue: Add a CONTRIBUTING.md guide to the repository

## Title
Add a CONTRIBUTING.md file explaining how to file issues, open pull requests, and contribute

## Labels
- documentation
- enhancement

## Description

### Problem Statement
This repository contains only a `README` file and no guidance for
contributors. Anyone who wants to file an issue or open a pull request has
nowhere to look for the expected process. A `CONTRIBUTING.md` file at the
repository root is the standard place for this guidance, and its absence
makes the project harder to adopt for new and returning open-source
contributors.

### Proposed Solution
Add a single new file, `CONTRIBUTING.md`, at the repository root. It should
be short and cover:

1. How to file an issue (what makes a good issue, where to file it).
2. How to open a pull request (fork, branch, change, PR expectations).
3. The basic expectations for a contribution (scope, clarity, one logical
   change per pull request).

This is a documentation-only change. There is no build system, test suite,
or source code in this repository, so nothing else needs to change.

### User Stories
- As a new open-source contributor, I want to know how to file an issue so
  that my report is useful and gets looked at.
- As a returning contributor, I want a quick reminder of the pull request
  process so that I follow the project's conventions without asking.
- As a maintainer, I want contributors to arrive with the right process
  already in mind so that I spend less time coaching them.

### Acceptance Criteria
- [ ] A file named `CONTRIBUTING.md` exists at the repository root.
- [ ] It explains how to file an issue.
- [ ] It explains how to open a pull request.
- [ ] It states the basic expectations for a contribution.
- [ ] It is written in Markdown and uses no external tooling, templates, or
  build steps.
- [ ] No other files are modified or removed.

### Out of Scope
- Adding a code of conduct.
- Adding issue or pull request templates.
- Renaming or rewriting the existing `README` (note: the current `README`
  has no `.md` extension; this change leaves it untouched).
- Adding CI, tests, or build configuration.

### Dependencies
- None. This is a standalone documentation file.

### Related Issues
- None.
