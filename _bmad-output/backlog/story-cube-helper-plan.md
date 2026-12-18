---
title: 'Add a cube helper to the math library'
type: 'feature'
ticket: '1'
created: '2026-12-18'
status: 'built'
baseline_revision: 'da01544'
route: 'oneshot'
route_source: 'auto'
risk: 'low'
review: 'quick'
review_source: 'pinned'
lenses_ran: [quick]
review_loop_iteration: 0
context:
  - '{project-root}/AGENTS.md'
  - '{project-root}/_bmad-output/architecture-repo-alpha/architecture-repo-alpha.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The math library has no `cube` helper, so callers repeat a multiplication expression to raise a number to the third power (issue #73, story `_bmad-output/backlog/story-cube-helper.md`).

**Approach:** Add `cube(value)` to `src/math.js` returning the value cubed, matching the existing `abs`/`ceil`/`floor`/`sign` validation style: throw `Error('Parameter must be a number')` for non-number input and pass `NaN` through as `NaN`. Export it from the final `module.exports` declaration (AD-3) and add focused assertions to the hand-written suite before the final summary/exit block (AD-1).

Constraints: do not change existing helper behavior or existing assertions; no new dependencies and no test-framework change; `cube` joins the final `module.exports`; the suite summary and exit-code block stays last in `tests/math.test.js`.

</frozen-after-approval>

## Implementation Notes

Oneshot route: under 100 lines across two files (`src/math.js`, `tests/math.test.js`), following the existing single-argument helper pattern; no intent gaps.

- `npm` is not installed in this worktree environment; the package's `test` script was run with `bun run test` (executes `node tests/math.test.js`) and `node tests/math.test.js` directly.
- Added `assertThrowsError` to the suite so the `cube` rejection tests assert the exact `Parameter must be a number` message, matching the story's REQ-02 verification table.

## Plan Change Log

## Review Triage Log

- `tests/math.test.js:148-149` — non-number assertions used message-agnostic `assertThrows` — **low**, routed **patch**: real gap against story REQ-02, fixed by adding `assertThrowsError` and asserting the exact message.
- `_bmad-output/` evidence — plan had no recorded verification/evidence — **medium**, routed **patch**: AD-4 requires plan and evidence; added `_bmad-output/evidence-cube-helper/evidence.md` and recorded the run result below.

## Verification

**Commands:**
- `bun run test` (package `test` script, `node tests/math.test.js`) -- result: PASS, 101 passed, 0 failed, exit 0.
- `node tests/math.test.js` -- result: PASS, 101 passed, 0 failed, exit 0.

**Manual checks (if no CLI):**
- `require('./src/math.js').cube` is a function after the change.
