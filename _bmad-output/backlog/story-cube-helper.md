---
id: 1
type: story
title: "Add a cube helper to the math library"
parent: ""
covers: []
okrs: []
invariants: []
context: ["AGENTS.md", "_bmad-output/architecture-repo-alpha/architecture-repo-alpha.md"]
after: []
assignee: ""
refined: true
hitl: false
risk: low
---

# Add a cube helper to the math library

## Description

The math library gains a `cube` helper that returns a number raised to the third power, with matching tests in the hand-written suite. Callers can compute cubes without repeating a multiplication expression.

## Requirements

- **REQ-01 — Cube value:** WHEN `cube` receives a number, the math library shall return that number multiplied by itself three times.
- **REQ-02 — Non-number input:** IF `cube` receives a non-number value, THEN the math library shall throw an Error reading `Parameter must be a number`.
- **REQ-03 — NaN propagation:** WHEN `cube` receives `NaN`, the math library shall return `NaN`.
- **REQ-04 — Export:** WHEN a caller requires the math library, the math library shall expose `cube` beside the existing helpers.
- **REQ-05 — Test coverage:** WHEN the test suite runs, the suite shall check `cube` for positive, negative, zero, `NaN`, and non-number inputs.

## Invariants & Boundaries

- Must not change: existing math helper behavior and their existing test assertions.
- Must not change: `cube` joins the final `module.exports` declaration (AD-3), with no new dependencies and no test framework change.
- Must not change: the suite's summary and exit-code block stays last in the test file (AD-1).

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| REQ-01 | `cube(2)`, `cube(-3)`, `cube(0)` | `8`, `-27`, `0` | `npm test` |
| REQ-02 | `cube("2")`, `cube(undefined)` | throws Error `Parameter must be a number` | negative test in `npm test` |
| REQ-03 | `cube(NaN)` | `NaN` | `npm test` |
| REQ-04 | `require('../src/math.js').cube` | function is defined | `npm test` |

Verify: `npm test` passes with new cube assertions and `cube` is importable from the math module.

## References

- architecture — _bmad-output/architecture-repo-alpha/architecture-repo-alpha.md, AD-1 and AD-3
- guidance — AGENTS.md, Conventions that differ from defaults; Running and verifying

## Notes

- Decision: 2026-12-18 — target `src/math.js` and the hand-written Node suite in `tests/math.test.js`, following existing conventions; `src/math.ts` does not exist.
- Decision: 2026-12-18 — standalone story in `backlog/`; no epic covers this work.
- Decision: 2026-12-18 — match the existing `Parameter must be a number` error and `NaN` pass-through used by `abs`, `ceil`, `floor`, and `sign`.
