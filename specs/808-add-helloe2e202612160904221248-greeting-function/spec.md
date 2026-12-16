# Feature Specification: Add HelloE2E202612160904221248 greeting function and test (cross-repo spawn e2e)

**Feature Branch**: `fabrik/issue-808`
**Created**: 2026-12-16
**Status**: Specified
**Input**: User description: "Add one exported function and one test to the `pkg/greeting` package of this repo. This is the beta half of a cross-repo e2e regression scenario for on-demand spawn-target repo init (#803) and per-run-unique fixture tokens (#1308). The parent issue is in `handarbeit/fabrik-test-alpha` (#12386). The parent's work depends on this change landing first, because alpha's `main.go` cannot import a function that does not exist yet. Requirements: (1) In `pkg/greeting/greeting.go`, append an exported function named exactly `HelloE2E202612160904221248` with the signature `func HelloE2E202612160904221248() string`. It must return exactly the string literal `\"e2e-cross-repo-spawn-20261216-090422-1248\"`. (2) Follow the existing layout of the file. Each function is an append-only entry with a doc comment of the form `// HelloE2E202612160904221248 returns the sentinel string for the cross-repo spawn regression test.` Place the new function after the last existing `HelloE2E…` function (currently `HelloE2E202612160601123138`). (3) In `pkg/greeting/greeting_test.go`, append a test named exactly `TestHelloE2E202612160904221248`. It must declare `const want = \"e2e-cross-repo-spawn-20261216-090422-1248\"`, call `HelloE2E202612160904221248()`, and report with `t.Errorf` if the result does not equal `want`. Mirror the structure of the existing `TestHelloE2E…` tests. (4) Use the function name and the string literal verbatim as written above. Do not invent a different name or generate a new token. The parent scenario's final assertion matches this exact text in this repo. Scope: change only `pkg/greeting/greeting.go` and `pkg/greeting/greeting_test.go`; do not modify, reorder or remove any existing function or test; no other files, dependencies or behaviour should change. Acceptance: `go build ./...` and `go test ./...` pass; `HelloE2E202612160904221248()` returns `e2e-cross-repo-spawn-20261216-090422-1248`; a passing test for it exists in `pkg/greeting/greeting_test.go`; the PR for this issue is merged to beta `main`, after which the parent (alpha) updates its `go.mod` pin to that merged commit. PR wording: the PR body must contain `Closes #<this issue number>`. It may mention the parent issue handarbeit/fabrik-test-alpha#12386 for context only, with no closing keyword (`Closes`/`Fixes`/`Resolves`) next to it."

## Background

This repo is the "beta" half of a cross-repo end-to-end regression scenario. The scenario exercises on-demand initialisation of a spawn-target repository (#803) and per-run-unique fixture tokens (#1308). The parent issue lives in `handarbeit/fabrik-test-alpha` (#12386) and spawned this issue as one part of a multi-issue decomposition.

The parent's work depends on this change landing first: alpha's `main.go` imports the new function from this repo's `pkg/greeting` package, so it cannot build until the function exists on beta `main`. The scenario's final assertion looks for the exact function name and sentinel string in this repo, so both must be used verbatim, never renamed or regenerated.

The existing `pkg/greeting` package already follows an append-only pattern: each earlier run added one `HelloE2E…` function that returns a per-run sentinel string, with a matching `TestHelloE2E…` test. The most recent entry is `HelloE2E202612160601123138`. This change adds the next entry in the same shape.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Beta exposes the new sentinel function (Priority: P1)

As the cross-repo e2e scenario, I need `pkg/greeting` in this repo to export `HelloE2E202612160904221248`, returning the agreed sentinel string, so that the parent in alpha can import it and the scenario's final assertion can find the exact text here.

**Why this priority**: It is the whole deliverable. The parent's work cannot build until it lands on beta `main`.

**Independent Test**: Call `HelloE2E202612160904221248()` and compare the result to `e2e-cross-repo-spawn-20261216-090422-1248`. Run `go build ./...` and `go test ./...`.

**Acceptance Scenarios**:

1. **Given** the change is applied, **When** `HelloE2E202612160904221248()` is called, **Then** it returns exactly `e2e-cross-repo-spawn-20261216-090422-1248`.
2. **Given** the change is applied, **When** `go build ./...` is run, **Then** it succeeds.
3. **Given** the change is applied, **When** `go test ./...` is run, **Then** it passes, including `TestHelloE2E202612160904221248`.

---

### User Story 2 - Existing entries are untouched (Priority: P2)

As a maintainer, I need the change to be purely additive, so that earlier scenario runs' functions and tests keep working unchanged.

**Why this priority**: Earlier sentinels may be matched by other scenarios; altering them would break unrelated runs.

**Independent Test**: Review the diff: it contains only additions in `pkg/greeting/greeting.go` and `pkg/greeting/greeting_test.go`, and no existing line is modified, reordered or removed.

**Acceptance Scenarios**:

1. **Given** the change is applied, **When** the diff is inspected, **Then** only the two named files changed and all changes are additions.
2. **Given** the change is applied, **When** the existing `HelloE2E…` tests run, **Then** they all still pass.

---

### Edge Cases

- The function name and string literal must match the issue text character for character; a transposed digit would break the parent's import and the scenario's final assertion.
- The new function must come after the last existing `HelloE2E…` function (`HelloE2E202612160601123138`), not be inserted elsewhere.
- The PR body must contain `Closes #808` but must not place a closing keyword next to the parent issue reference (`handarbeit/fabrik-test-alpha#12386`); that reference is context only.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: `pkg/greeting/greeting.go` MUST export a function named exactly `HelloE2E202612160904221248` with signature `func HelloE2E202612160904221248() string`.
- **FR-002**: `HelloE2E202612160904221248()` MUST return exactly the string `e2e-cross-repo-spawn-20261216-090422-1248`.
- **FR-003**: The new function MUST carry the doc comment `// HelloE2E202612160904221248 returns the sentinel string for the cross-repo spawn regression test.` and be placed after the last existing `HelloE2E…` function, matching the file's append-only layout.
- **FR-004**: `pkg/greeting/greeting_test.go` MUST contain a test named exactly `TestHelloE2E202612160904221248` that declares `const want = "e2e-cross-repo-spawn-20261216-090422-1248"`, calls `HelloE2E202612160904221248()`, and reports a mismatch with `t.Errorf`, mirroring the existing `TestHelloE2E…` tests.
- **FR-005**: The change MUST modify only `pkg/greeting/greeting.go` and `pkg/greeting/greeting_test.go`, and MUST NOT modify, reorder or remove any existing function or test, nor add dependencies or change behaviour elsewhere.
- **FR-006**: The PR body MUST contain `Closes #808`. It MAY mention `handarbeit/fabrik-test-alpha#12386` for context only, with no closing keyword (`Closes`/`Fixes`/`Resolves`) adjacent to it.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: `go build ./...` and `go test ./...` both pass on the change.
- **SC-002**: `HelloE2E202612160904221248()` returns `e2e-cross-repo-spawn-20261216-090422-1248`, verified by a passing `TestHelloE2E202612160904221248`.
- **SC-003**: The diff touches exactly two files and contains no deletions or modifications of existing lines.
- **SC-004**: A search of beta `main` after merge finds both `HelloE2E202612160904221248` and `e2e-cross-repo-spawn-20261216-090422-1248` verbatim, so the parent scenario's final assertion succeeds and alpha can pin its `go.mod` to the merged commit.

## Assumptions

- The name and sentinel string given in the issue are authoritative and final; no new token is generated.
- The existing `TestHelloE2E…` tests use the `const want` / `t.Errorf` shape, and the new test follows it.
- Updating alpha's `go.mod` pin after merge is handled by the parent issue, not here.

## Out of Scope

- Any change to files other than `pkg/greeting/greeting.go` and `pkg/greeting/greeting_test.go`.
- Changes to existing greeting functions or tests (including reordering or cleanup).
- Alpha-side work: importing the function in alpha's `main.go` and updating its `go.mod` pin (tracked by `handarbeit/fabrik-test-alpha#12386`).

## Source References

- Parent issue: `handarbeit/fabrik-test-alpha#12386`
- Related Fabrik work: #803 (on-demand spawn-target repo init), #1308 (per-run-unique fixture tokens)
