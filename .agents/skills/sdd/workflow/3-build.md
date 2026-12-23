# 3. Build

Code and checks. No new file: tick the steps and write the results in `plan.md`.

1. Work step by step with `ponytail`. For UI also use `frontend-design` and `emil-design-eng`, and `bento` for card grids. Mark a deliberate simplification with `shortcut: <the limit>, <when to upgrade>`.
2. Write the tests from the plan together with the code.
3. If the plan turns out wrong, stop, update it and get approval.
4. Run every command from «Стек і перевірки» plus `git diff --check`, and record the real result. A check that does not exist is recorded as missing.
5. For UI, look at it in the browser (`run`, `claude-in-chrome`): every language, widths 1440, 834 and 390 px, console errors. UI is not verified without it.
6. Fill in the result for every `AC`. Fix failures now.

No gate: go straight to Review, unless a check fails and you cannot fix it.
