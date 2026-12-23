# 1. Spec

What we are building and how we will know it works. Artifact: `spec.md` from `templates/spec.md`.

1. Read `context/`, `docs/<topic>/README.md`, `dev-notes.txt`, then the code the feature touches. Check that «Стек і перевірки» in `AGENTS.md` is still true.
2. Ask first: does this need to exist? Put everything nobody asked for under «Поза обсягом».
3. Clarify with the `grilling` skill: behavior, roles, errors, empty states, edge cases, copy. Look facts up yourself; leave decisions to the owner. If everything is already clear, skip the interview and say so.
4. For a new look, propose a direction with `frontend-design`; for card grids also use `bento`.
5. Write acceptance criteria as `AC-1`, `AC-2`… Each one can be observed or tested.

**Gate:** no blocking question is open and the owner approved. Set `APPROVED`.
