# 2. Plan

The smallest safe way to do it. Artifact: `plan.md` from `templates/plan.md`.

1. Follow the order from `ponytail`: already in the codebase → standard library or platform → installed dependency → new code. Justify every new dependency.
2. Split the work into small steps. For each: the files and the criteria it covers.
3. Give every `AC` a check: an automated test for non-trivial logic, otherwise an exact manual check.
4. Name the risks: data migrations, what may break, how to roll back.

**Gate:** every `AC` has a step and a check, and the owner approved. Set `APPROVED`.
