# Feature Specification: Add run-unique greeting function to beta

**Feature Branch**: `fabrik/issue-806`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "Add HelloE2E202612160601123138 greeting function and test (e2e cross-repo spawn) — Add an exported function named exactly `HelloE2E202612160601123138` to `pkg/greeting`, returning `e2e-cross-repo-spawn-20261216-060112-3138`, with a test `TestHelloE2E202612160601123138`."

## Background

The alpha repo (`handarbeit/fabrik-test-alpha`) is about to call a new exported function from this repo's `pkg/greeting` package. That function does not exist yet, so this issue adds it along with a test. It must land before the alpha change, because alpha cannot import a function that does not exist.

This is an end-to-end regression scenario for on-demand spawn-target repo initialisation (#803) and per-run-unique fixture tokens (#1308). A later assertion checks this repo's default branch for the exact text below, so the names and values MUST be used verbatim. Do not invent, rename, regenerate or alter the case, digits or hyphens of any of them.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Sentinel function and test exist on the default branch (Priority: P1)

The parent (alpha) change, and the later end-to-end assertion, rely on `pkg/greeting` exporting a run-unique sentinel function that returns a known string, with a passing test pinning that value.

**Why this priority**: It is the whole change. Alpha cannot compile against the package, and the end-to-end assertion cannot succeed, until this lands.

**Independent Test**: Run `go build ./...` and `go test ./...` in this repo; confirm `TestHelloE2E202612160601123138` passes. Search the default branch after merge for both required strings.

**Acceptance Scenarios**:

1. **Given** the change is merged, **When** `HelloE2E202612160601123138()` is called, **Then** it returns exactly `e2e-cross-repo-spawn-20261216-060112-3138`.
2. **Given** the change is merged, **When** `go test ./...` runs, **Then** all existing tests and the new test pass.
3. **Given** the change is merged, **When** the default branch is searched, **Then** it contains both `HelloE2E202612160601123138` and `e2e-cross-repo-spawn-20261216-060112-3138`.

---

### Edge Cases

- Any deviation in case, digits or hyphens in the function name or returned string breaks the downstream assertion, so both must be copied exactly.
- The change is purely additive; existing sentinel functions and tests must remain unchanged.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: Add an exported function named exactly `HelloE2E202612160601123138` to `pkg/greeting/greeting.go`. It takes no arguments and returns `string`.
- **FR-002**: It MUST return exactly the string `e2e-cross-repo-spawn-20261216-060112-3138`.
- **FR-003**: Add a test named `TestHelloE2E202612160601123138` to `pkg/greeting/greeting_test.go`. It asserts that the function returns exactly `e2e-cross-repo-spawn-20261216-060112-3138`, and it MUST pass.
- **FR-004**: Follow the existing style in both files. Append the new function after the last existing `HelloE2E…` function, with a doc comment of the form `// HelloE2E202612160601123138 returns the sentinel string for the cross-repo spawn regression test.` Append the new test after the last existing `TestHelloE2E…` test, using a `const want = "e2e-cross-repo-spawn-20261216-060112-3138"` and a `got != want` check that calls `t.Errorf`.
- **FR-005**: Do not change or remove any existing function or test. The change is purely additive.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: `go build ./...` and `go test ./...` both pass in this repo with the change applied.
- **SC-002**: After merge, the default branch contains both the text `HelloE2E202612160601123138` and the text `e2e-cross-repo-spawn-20261216-060112-3138`.
- **SC-003**: The diff touches only `pkg/greeting/greeting.go` and `pkg/greeting/greeting_test.go` (plus the engine-written spec file), and removes no existing lines.

## Assumptions

- The most recent existing sentinel is `HelloE2E202611270131363503` with test `TestHelloE2E202611270131363503`; the new function and test are appended after them, matching the file's existing pattern.
- The PR's own `Closes #806` is the only closing keyword it carries.

## Out of Scope

- Any change to the alpha repo (tracked separately in the parent issue).
- New packages, new dependencies, or changes to `go.mod`.

## Problem

The alpha repo (`handarbeit/fabrik-test-alpha`) is about to call a new exported function from this repo's `pkg/greeting` package. That function does not exist yet. This issue adds it, along with a test. It must land before the alpha change, because alpha cannot import a function that does not exist.

This is an end-to-end regression scenario for on-demand spawn-target repo initialisation (#803) and per-run-unique fixture tokens (#1308). A later assertion checks this repo's default branch for the exact text below, so the names and values MUST be used verbatim. Do not invent, rename, regenerate or alter the case, digits or hyphens of any of them.

## Scope

- Only `pkg/greeting/greeting.go` and `pkg/greeting/greeting_test.go` change.
- No new packages, no new dependencies, and no changes to `go.mod`.
- Do not touch the alpha repo. That change is tracked separately in the parent issue.

## Acceptance

- `go build ./...` and `go test ./...` pass in this repo.
- After merge, the default branch contains both the text `HelloE2E202612160601123138` and the text `e2e-cross-repo-spawn-20261216-060112-3138`.
- The PR for this issue mentions the parent only by bare number, with no closing keyword, and closes this issue with `Closes #<this issue>`.

---

*Spawned by Fabrik from parent issue handarbeit/fabrik-test-alpha#12217 as a multi-issue decomposition. The parent's plan is at the link above.*
