# CLAUDE.md

## Status file

STATUS.md is read by Jimmy's claude.ai assistant as the source of truth. Whenever a change affects scope, stack, hosting, URLs, shipped features, open bugs, or next phases, update STATUS.md and its Last updated date in the SAME commit.

## Status handoff

At the end of every session where anything changed (code, decisions, or plans), update STATUS.md: bump Last updated, rewrite the TL;DR, move finished items to Shipped recently, and refresh In progress / Next up / Needs Jimmy. Commit it with the session's other changes and push. Never put secrets, API keys, env values, passwords, or client/patient personal details in STATUS.md. Assume this file is public.

## Vibe Coding Playbook (added 2026-11-30)

Everything above this heading is unchanged. These sections add to it. Where a
playbook rule conflicts with a project rule (here or in `README.md`), the
project rule wins, and a "Project rule above takes precedence" note says why.

### Project

- Static HTML plus one stylesheet (`assets/site.css`). Pages: `index.html` and
  `howto/index.html`. Small inline scripts handle the light/dark toggle. No
  build step, no `package.json`, no Node.
- Run: open `index.html` in a browser. A planned move to Astro would use port
  3140 (README).
- Deploy: push to `main`; GitHub Pages publishes from the branch. `CNAME` must
  stay (README).
- Tests: none exist and no test runner is installed. Playwright is not
  installed.
- Everything committed here is served publicly by GitHub Pages, including
  Markdown files. Never commit anything private.

### Communication rules

- End every task with a summary of 5 lines or fewer: what changed, what was
  tested and how, what is NOT tested, risks, and decisions needed from me.
- Don't dump long logs or full files unless I ask.
- When you need my input, ALWAYS use the AskUserQuestion tool. Never ask
  open-ended questions in chat.
- Before any non-trivial change, state your assumptions in one line. Ask first
  if a wrong guess would waste real time.
- Start bigger tasks in plan mode.

### Testing rules

- Before building a feature, turn each acceptance criterion in the spec into a
  test, and show me the test list first.
- Tests must fail before the feature exists and pass after it's built.
- Never edit a test just to make it pass without telling me why.
- Every user-facing feature or page change needs a Playwright check of its main
  flow, in both light and dark themes.
  - Project rule takes precedence: the site has no Node and no build step so
    that Jarren can run it himself. Until that changes (see
    `docs/setup-plan.md`), this check is a manual pass with the Playwright MCP,
    reported as manual, and Playwright is not added to the repo.
- Run the full test suite and show me the results before saying a task is done.
  Today that means the manual check above, plus confirming every internal link
  resolves.

### Architecture rules

Adapted for a folder-routed static site. See `docs/decisions.md`.

- A page at `/name` is `name/index.html`. Pages stay where GitHub Pages serves
  them; **never move a page file** to satisfy a module rule.
- Page-specific script and style stay with the page. Code used by more than one
  page goes in `assets/` (today: `assets/site.css`).
- Shared code goes in `assets/`.
- Ask me before changing anything outside the current page or feature.
- New features get a new page folder or a new file in `assets/`, not more code
  added to an unrelated page.

### Workflow rules

- Commit after every working step with a clear message.
- Before finishing, list the files you touched and what else could be affected.
- Never put secrets in code. Use `.env`, and make sure it's in `.gitignore` (it
  is). This site needs no secrets; anything committed is public.
- Add logging to new features.
  - There is no server, so there is nothing to log to. Do not add analytics or
    an error reporter without asking. See `docs/setup-plan.md`.
- Read `docs/decisions.md` before changing architecture, and add a line for each
  new decision.

### Second-opinion review

- When I ask for a review, review as if you didn't write the code. Report only
  bugs, security holes, or data-loss risks, each tied to a spec requirement or a
  failing test. No style nitpicks.
- External reviewers (like Codex) are read-only. Only Claude Code edits code.

### Lessons learned

- 2026-11-30: Asked an open-ended question in chat instead of using AskUserQuestion. Every question goes through the tool.
