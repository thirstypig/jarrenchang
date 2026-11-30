# STATUS — jarrenchang
Last updated: 2026-11-30
TL;DR: Jarren's site is live as a placeholder front page plus a beginner's guide, with no site changes since July. The only open item is the playbook docs pull request waiting for your review; real content is up to Jarren.

## What it is
Jarren Chang's personal site: a placeholder front page plus a beginner's guide (`/howto`) so he can run the site himself. Per the README: "The point of this repo isn't the site — it's that Jarren can run it himself."
- Front page: a list of ideas for what to add, links to other family sites, and a promise to transfer the domain and hosting to him.
- `/howto` is an operator's manual written for someone who has never used a terminal.

## Stack & hosting
- Static HTML + one stylesheet (`assets/site.css`); no build step, no `package.json`. Light/dark theme toggle saved in localStorage.
- GitHub Pages branch deploy from `thirstypig/jarrenchang`; push to `main` publishes.
- DNS at Squarespace: apex A/AAAA records to GitHub Pages, `www` CNAME to `thirstypig.github.io`.
- No CI workflows or tests. CLAUDE.md added 2026-11-11.

## URLs
- Live: https://jarrenchang.com
- Guide: https://jarrenchang.com/howto/
- Repo: https://github.com/thirstypig/jarrenchang

## Shipped recently
- 2026-11-11: STATUS.md and CLAUDE.md added for Claude chat sync.
- 2026-07-31: Fixed highlighted text disappearing in dark mode.
- 2026-07-31: Added the operator's manual (`/howto`) and switched to UW colors and modern type.
- 2026-07-31: Added the handoff promise to the footer.
- 2026-07-31: Added links to Uncle Jimmy's /now page and to Tobin's and Rhys's sites.
- 2026-07-31: Placeholder front page; custom domain claimed.

## In progress
- PR #1 (setup/playbook): adds the Vibe Coding Playbook rules to CLAUDE.md, plus `docs/decisions.md`, a spec template and `docs/setup-plan.md`. Adapted for a no-build site: pages stay at `name/index.html`, shared code in `assets/`, and browser checks are a manual Playwright pass rather than a Node test suite. Docs only; awaiting Jimmy's review.

## Open issues / blockers
- None recorded.
- Warning in README: when the site moves to a GitHub Actions build, `CNAME` must end up in the build output, or each deploy silently drops the custom domain.

## Next up
1. Review and merge PR #1.
2. README mentions a planned move to Astro (dev server on port 3140). No date or order recorded.
3. Content is up to Jarren; the front page lists ideas, not a plan.

## Recent decisions
- 2026-11-30: Browser checks stay a manual Playwright pass, not a test framework. Why: adding Node would break the "Jarren can run it himself" design.
- 2026-07-31: Switched to UW colors and modern type, alongside adding the operator's manual. Why: unknown.

## Needs Jimmy
- Review and merge PR #1. Before merging, note that GitHub Pages serves this repo's Markdown files publicly (as it already does README.md, CLAUDE.md and STATUS.md); they contain nothing private.
