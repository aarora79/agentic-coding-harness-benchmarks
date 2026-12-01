# Implementation Summary: Add a CONTRIBUTING.md Guide

*Created: 2026-12-01*
*Baseline ref: `master` (commit `7fd1a60b01f91b314f59955a4e4d4e80d8edf11d`)*
*Patch: `./patch.diff`*
*Related LLD: `./lld.md`*

## What Changed

Added a root-level `CONTRIBUTING.md` that welcomes contributors and explains how to file a useful issue, open a focused pull request, and meet basic expectations for respectful, honest collaboration. The guide explicitly notes that this repository currently has no documented build or test workflow, so it does not invent a toolchain or CI requirement.

The patch contains exactly one new file. The existing `README` and all other repository content are unchanged.

## Files Touched

| File | Change | Lines +/- | Notes |
|------|--------|-----------|-------|
| `CONTRIBUTING.md` | added | +37 / -0 | Root-level issue, pull request, and contribution-expectation guide. |

## How to Apply

From a clean checkout of the repository at the baseline ref:

```bash
git -C /path/to/Hello-World apply /home/ubuntu/repos/agentic-coding-harness-benchmarks/benchmarks/swe-benchmark-data/ergo-1.0/omp/swe3/Hello-World/add-contributing-guide/patch.diff
```

For a portable application command, replace `/path/to/Hello-World` with the checkout path and the absolute artifact path with the path to `patch.diff` on the reviewing machine. Applying the patch creates `CONTRIBUTING.md` and does not require a commit.

## Deviations from the LLD

None. The implementation matches the reviewed design.

## Not Implemented / Follow-ups

None within the requested scope. A code of conduct, security policy, issue forms, pull request template, support channel, and project-specific build/test instructions remain intentionally out of scope. They should only be added if maintainers define and adopt those policies or workflows.

## Verification (Not Executed)

The target repository has no application tests, build system, linter, or runtime, so no project test or build command was run. `testing.md` provides the documentation checks and contributor walkthroughs for a human reviewer.

Git-level verification was performed on the implementation: the patch is non-empty, was captured against baseline commit `7fd1a60b01f91b314f59955a4e4d4e80d8edf11d`, and passed `git apply --check` against a clean baseline before being re-applied to the working clone. The staged diff contains one file with 37 added lines and no deletions.
