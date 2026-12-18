# Evidence — issue #71 `square(number)`

- **Plan:** `_bmad-output/plans/plan-square.md` (owner-approved before implementation)
- **Issue:** https://github.com/DogaOztuzun/branchdeck-test-alpha/issues/71
- **Pull request:** https://github.com/DogaOztuzun/branchdeck-test-alpha/pull/72

## Change

- `src/math.js`: added `square(value)` — validates that the input is a finite number (throws
  `Error` for non-number, `NaN`, `Infinity`, `-Infinity`) and returns `value * value`; appended
  to the final `module.exports` (AD-3). No existing function or export changed.
- `tests/math.test.js`: added focused `square` assertions (positive, negative, zero, decimal,
  non-number, `NaN`, `±Infinity`) before the final summary/exit block (AD-1).

## Verification

- Command: `npm test`
- Result: PASS — 107 passed, 0 failed.
- Plan approval: owner approved the plan in the Orbit thread before implementation (AD-5).

## Risk

- Low; standalone pure function, no dependencies, no changes to existing behavior.
- Branch pushed and PR opened; not merged — owner merges.
