# Feature Specification: Add HelloE2E202612161250224888 sentinel to pkg/greeting

**Feature Branch**: `fabrik/issue-824`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description:

> ## Problem
>
> `handarbeit/fabrik-test-alpha#12510` is an end-to-end regression scenario for cross-repo decomposition. It needs a new exported greeting function in this repo, because alpha's `main.go` will call it. Alpha cannot be built until this function exists on this repo's `main`, so this change must land first.
>
> ## Requirements
>
> - In `pkg/greeting/greeting.go`, add the exported function `HelloE2E202612161250224888() string`. It must return exactly the literal `e2e-cross-repo-spawn-20261216-125022-4888`.
> - Place it after the last existing `HelloE2E...` function. Give it a doc comment in the same style as its neighbours: `// HelloE2E202612161250224888 returns the sentinel string for the cross-repo spawn regression test.`
> - In `pkg/greeting/greeting_test.go`, add `TestHelloE2E202612161250224888`, following the shape of the neighbouring tests: `const want = "e2e-cross-repo-spawn-20261216-125022-4888"`, then compare `HelloE2E202612161250224888()` against it and call `t.Errorf` on a mismatch.
> - Use the exact function name and string literal above, verbatim. A per-run-unique token is already baked into them, and the scenario's final assertion checks for exactly this text in this repo. Do not invent a different name or value.
>
> ## Scope
>
> - Add only this one function and its one test.
> - Do not modify, reorder or remove any existing function or test.
> - No other files or packages change.
> - If `pkg/greeting` does not exist, create it with these two files; this exercises on-demand spawn-target initialization (#803).
>
> ## Acceptance
>
> - `go test ./pkg/greeting/...` passes, including the new test.
> - `HelloE2E202612161250224888()` returns exactly `e2e-cross-repo-spawn-20261216-125022-4888`.
> - The change is merged to this repo's default branch so that `handarbeit/fabrik-test-alpha` can pin it.
>
> *Spawned by Fabrik from parent issue handarbeit/fabrik-test-alpha#12510 as a multi-issue decomposition. The parent's plan is at the link above.*

## Background

`handarbeit/fabrik-test-alpha#12510` is an end-to-end regression scenario for cross-repo decomposition. Its parent plan spawned this issue in this repository because alpha's `main.go` will call a new exported greeting function that must exist here. Alpha cannot be built until the function exists on this repository's default branch, so this change must land first. The scenario's final assertion checks for the exact function name and string literal in this repo. Both embed a per-run-unique token, so they must be used verbatim.

`pkg/greeting` already exists and holds earlier sentinel functions of the same kind, each paired with a test. This change follows that established pattern.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Provide the sentinel function for the cross-repo scenario (Priority: P1)

The cross-repo regression scenario needs an importable sentinel function in this repository's greeting package, returning a fixed per-run string, so that alpha can call it and the scenario's final assertion can find it.

**Why this priority**: It is the only deliverable. Alpha cannot build, and the scenario cannot pass, without it.

**Independent Test**: Run the greeting package tests. The new test passes, and calling the function returns exactly the expected literal.

**Acceptance Scenarios**:

1. **Given** the default branch with the change merged, **When** `HelloE2E202612161250224888()` is called, **Then** it returns exactly `e2e-cross-repo-spawn-20261216-125022-4888`.
2. **Given** the change applied, **When** `go test ./pkg/greeting/...` is run, **Then** all tests pass, including `TestHelloE2E202612161250224888`.
3. **Given** the change merged to the default branch, **When** `handarbeit/fabrik-test-alpha` pins this repository, **Then** the function is available to it.

---

### Edge Cases

- Existing sentinel functions and tests must remain untouched, with no reordering, renaming or removal.
- If `pkg/greeting` were absent, it would be created containing only the function file and its test file. It is present today, so this case does not apply.
- The string literal must match exactly. There must be no trailing whitespace or newline, and no variation in the token.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: The greeting package MUST expose an exported function `HelloE2E202612161250224888() string` that returns exactly `e2e-cross-repo-spawn-20261216-125022-4888`.
- **FR-002**: The function MUST be placed after the last existing `HelloE2E...` function in the greeting package's source file.
- **FR-003**: The function MUST carry the doc comment `// HelloE2E202612161250224888 returns the sentinel string for the cross-repo spawn regression test.`, matching the style of its neighbours.
- **FR-004**: The greeting package's test file MUST contain `TestHelloE2E202612161250224888`, following the neighbouring tests' shape: declare `const want = "e2e-cross-repo-spawn-20261216-125022-4888"`, compare the function's result against it, and call `t.Errorf` on a mismatch.
- **FR-005**: The function name and string literal MUST be used verbatim as given, with no substitute name or value.
- **FR-006**: No existing function or test may be modified, reordered or removed, and no files other than the greeting package's source and test files may change, apart from this spec file, which the pipeline's Specify stage commits at `specs/<issue>-<slug>/spec.md`.

### Key Entities *(if applicable)*

- **Sentinel function**: An exported, argument-free function returning a fixed per-run-unique string, used by the cross-repo scenario to prove that a spawned change landed in this repo.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: `go test ./pkg/greeting/...` passes with the new test included.
- **SC-002**: The function returns a string exactly equal to `e2e-cross-repo-spawn-20261216-125022-4888`.
- **SC-003**: The code diff touches exactly two files (`pkg/greeting/greeting.go` and `pkg/greeting/greeting_test.go`), and every line in it is an addition. The pipeline-committed spec file is the only other file in the PR.
- **SC-004**: The change is merged to the default branch, so that `handarbeit/fabrik-test-alpha` can pin it and its build and final assertion can succeed.

## Assumptions

- The package directory `pkg/greeting` and both files already exist, so no new files or packages are created.
- The test follows the neighbouring tests' style, with the `want` constant and a `t.Errorf` mismatch check, and uses only the standard `testing` package.
- Landing on the default branch happens through the normal pipeline PR, and alpha pins the resulting state.
- The spec file at `specs/824-e2e-cross-repo-spawn-add/spec.md` is a pipeline artifact, as in earlier sentinel PRs, and is not counted against the "no other files" scope.

## Out of Scope *(optional)*

- Any change to existing sentinel functions or tests.
- Any change to `handarbeit/fabrik-test-alpha`, including its use of this function.
- Refactoring, deduplicating or generalizing the sentinel functions.
- Any other files, packages or documentation.
