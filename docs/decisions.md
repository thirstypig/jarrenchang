# Architecture decisions

One line per decision, newest at the bottom. Read this before changing
architecture, and add a line for each new decision.

- 2026-07-31: Plain static HTML and one stylesheet, no build step and no `package.json`, so Jarren can run the site himself (README: "The point of this repo isn't the site — it's that Jarren can run it himself").
- 2026-07-31: Hosted on GitHub Pages, deployed from the `main` branch; the custom domain lives in `CNAME`, which must survive any future move to an Actions build.
- 2026-11-30: Vibe Coding Playbook adopted. Its "each feature in its own folder" rule is adapted for a folder-routed static site: pages stay at `name/index.html` where GitHub Pages serves them, and shared code goes in `assets/`. No page file is ever moved to satisfy a module rule.
- 2026-11-30: Playwright checks are manual (Playwright MCP) for now, because adding Node to the repo would break the no-build-step decision above.
