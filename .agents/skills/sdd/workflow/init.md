# Init

Once per project: collect the facts from the owner and create `context/`. No application code and no scaffolding here.

1. **Look first.** Read `AGENTS.md`, `dev-notes.txt` and any code, manifests or documents already in the repo. Do not ask what you can find yourself. If `context/` exists, do not overwrite it: ask only about the gaps.
2. **Interview the owner** with the `grilling` skill (the same interview as `/grill-me`). Cover:
   - the product, its purpose and what counts as success;
   - users, roles and permissions;
   - main scenarios, pages, and what is out of the first version;
   - data: what is stored, what is personal or sensitive;
   - sign-in, payments, integrations;
   - languages, visual direction, references;
   - expected load, hosting, deadline;
   - stack. If the owner has no preference, propose one or two options with a recommendation. The owner decides.
   "I don't know yet" is a valid answer: record it as an open question.
3. **Stop.** Show a short summary and wait for the owner's confirmation.
4. **Write:**
   - `context/` from `templates/context/`, with the start date in `01-current-state.md`;
   - `AGENTS.md`: name, one-line description, «Стек і перевірки». List a check command only if it exists; otherwise write that it is not set up yet;
   - `.gitignore` and `.editorconfig`: add what the stack needs (build output, dependencies, indentation);
   - `README.md`: replace the template text with the project name, description and how to run it;
   - `dev-notes.txt`: create it empty if it is missing. After that only the owner writes there.
5. **Stack skills.** Find skills for the main technologies of the confirmed stack (framework, database, sign-in, payments, hosting):
   - Official first: the repository belongs to the vendor or the team behind the technology. Check it from the technology's own site or GitHub organization; the install count proves nothing. Search with `npx skills find <technology>`, narrow with `--owner <github-owner>`, list a repository with `npx skills add <owner/repo> --list`.
   - No official skill: say so. Offer a third-party one only if it is clearly useful, and mark it as unofficial. None is a fine result.
   - Read the whole `SKILL.md` and any scripts before proposing. Drop a skill that repeats one we have, brings its own process, or commits, pushes or deploys on its own.
   - Propose a short list, usually one to four: skill, source, official or not, what it gives this project. **Install only what the owner approves:** `npx skills add <owner/repo> -p --skill <name> -a codex -y`. `-a codex` puts it into `.agents/skills/`, which `.claude/skills` links to.
   - Add each one to the skills table in `AGENTS.md` with its stages. `sdd` and `ponytail` win over them.
6. **Stop.** List the files, the installed skills and the open questions, and propose the first feature as `docs/<topic>/<feature>/`. For an empty repo it is usually the project skeleton with its checks.
