# Plan — issue #71 `square(number)`

- **Status:** Approved — owner approved this plan in the Orbit thread on 2026-12-19 before implementation.
- **Source:** https://github.com/DogaOztuzun/branchdeck-test-alpha/issues/71
- **Architecture:** `_bmad-output/architecture-repo-alpha/architecture-repo-alpha.md` (AD-1, AD-3, AD-4, AD-5)
- **Evidence:** `_bmad-output/evidence-square/evidence.md`

## Proposed plan (approved)

- `src/math.js`: add `square(value)` returning `value * value`, throwing an `Error` for
  non-number input, `NaN`, `Infinity`, or `-Infinity`, and add it to the final
  `module.exports` (AD-3). Existing functions and exports stay unchanged.
- `tests/math.test.js`: add focused assertions for zero, positive and negative numbers,
  decimals, non-number input, `NaN`, and `±Infinity`, placed before the final summary/exit
  block (AD-1).
- `_bmad-output/`: add implementation evidence under `_bmad-output/evidence-square/` (AD-4).
- Verify with `npm test`, commit the intended files on `darq-darq-01a28b1a2d84`, push the
  branch, open a PR referencing issue #71 with `gh pr create`, check GitHub checks, and not
  merge.

## Approval

Owner response in the Orbit thread: "1 — Approve the plan; implement it, run npm test, commit,
push this branch, open the PR referencing issue #71 with gh, check GitHub checks, and do not
merge."

## Outcome

Implemented and verified in commit `9ccd2bb` on `darq-darq-01a28b1a2d84`; PR #72:
https://github.com/DogaOztuzun/branchdeck-test-alpha/pull/72. Verification details are in
`_bmad-output/evidence-square/evidence.md`.
