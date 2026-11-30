# Setup plan (Vibe Coding Playbook, 2026-11-30)

Plans only. Nothing here has been executed. Each item needs the owner's go-ahead.

## 1. Testing plan

**Today:** no tests, no test runner, no CI. The site is two pages
(`index.html`, `howto/index.html`) and one stylesheet.

**Tools:** the deliberate no-Node design means the lowest-friction option is
**no installed tooling**: a manual Playwright MCP pass from Claude Code before
each push. If automated tests are wanted later, add `@playwright/test` in a
separate `tests/` folder with its own `package.json`, run only in a GitHub
Actions workflow, so Jarren's edit-and-push loop never needs `npm install`.
That trade-off is the owner's call.

**First flows to cover:**

1. Home page loads at `/` with no console errors and no missing assets
   (stylesheet, fonts).
2. The light/dark toggle switches themes, persists across a reload, and text
   stays legible in both (including highlighted text, which broke once:
   commit `e345a28`).
3. The link to `/howto/` works, and `/howto/` renders its steps.
4. Every outbound link to the other family sites returns a page, not a 404.

## 2. Module isolation plan

**Constraint:** GitHub Pages serves `name/index.html` at `/name`. Page files
never move.

**Mapping today:** each page is its own feature (`index.html`,
`howto/index.html`); shared styling is `assets/site.css`. The light/dark toggle
script is duplicated inline in both pages.

**Order, lowest risk first:**

1. Move the duplicated inline theme script into `assets/theme.js`, loaded by
   both pages. Risk: if it loads late, the page flashes the wrong theme on load;
   keep it in `<head>` and not deferred.
2. Nothing else yet. With two pages, more structure would add steps for a
   beginner without removing any. Revisit if the site passes about five pages.

## 3. Logging plan

This is a static site with no server and no build, so there is nothing to log
on the server side, and none should be invented.

- **Deploys:** GitHub Pages' own deployment history is the only log.
- **Client errors:** not added. Any error reporter or analytics is a third party
  receiving visitors' data, and needs the owner's decision first.
  Recommendation: do not add one.
