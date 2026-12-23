# 4. Review

An independent look at the change. Artifact: `review.md` from `templates/review.md`.

## Rounds, 3 at most

1. Run both reviews on the whole change. Nothing is committed yet, so include new untracked files from `git status`:
   - `code-review`;
   - `ponytail-review`, in a fresh agent that has not seen this conversation. Give it the paths to the spec, the plan and the already rejected findings. If that is not possible, do it yourself and record that it was not independent.
2. For UI also run `web-design-guidelines` on the changed files.
3. Check every `AC` against the code.
4. Judge every finding: fix it, or reject it with a concrete reason. Do not raise a rejected one again without a new case. If you cannot tell whether something was intended, ask the owner.
5. After fixes repeat the checks from Build and start the next round. Still open after round 3: stop and let the owner decide.

## Finish

1. Collect `shortcut:` comments in the changed files with `ponytail-debt`.
2. Update `docs/<topic>/README.md` (from `templates/topic-readme.md` if new): how the topic works now, not its history. Update `context/` if the project state changed.
3. Prepare for the owner's reading: 3–5 places to look at first, with `file:line` and why; what was not checked; a commit message in Conventional Commits.
4. Reminders, one line each, only when due:
   - `/security-audit` for this change, if it touches sign-in, permissions, payments, file uploads or personal data;
   - from «Періодичні перевірки» in `context/01-current-state.md`: more than 30 days since the last run, or since the project start if it never ran. Skip `improve-animations` while the project has no animations. When a check has been run, update its date.

**Gate:** set `PASS` when both reviews ran, no finding is undecided and every `AC` holds; otherwise `CHANGES REQUESTED`. Then stop: the owner reads the code and commits.
