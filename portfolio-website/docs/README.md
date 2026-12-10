# Portfolio rebuild — documentation set

This folder is the **planning and instruction layer** for rebuilding
`portfolio-website` (the live site at <https://portfolio-joacoaguilar.vercel.app/>).

Nothing in this folder changes the running site. These files exist so that any
agent (or future you) can pick up the work without re-discovering it: what the
site is today, what is broken, what the new content and design must be, and in
what order to build it.

## Status

| Item | State |
| --- | --- |
| Code changes made | **None.** This pass produced Markdown only. |
| Dependencies installed/upgraded | **None.** Findings and commands are documented, not executed. |
| Deployments | **None.** Production is untouched. |
| Design direction | Decided: `professional` base + `minimal` whitespace (see `03-design-direction.md`). |
| Content source of truth | `02-content-and-positioning.md` (real roles from your CV, metrics marked `TODO`). |

## Read in this order

| # | File | What it answers |
| --- | --- | --- |
| 00 | `README.md` (this file) | Orientation, guardrails, doc map |
| 01 | `01-current-state-audit.md` | What exists today and what is broken, with file/line evidence |
| 02 | `02-content-and-positioning.md` | What the site must say to get interviews |
| 03 | `03-design-direction.md` | Which design skills to apply and the rules that keep it from looking AI-generated |
| 04 | `04-build-plan.md` | Phases, owners, acceptance criteria, sequencing |
| 05 | `05-dependencies-and-npm.md` | Verified npm/audit state, upgrade path, new deps worth considering |
| 06 | `06-qa-checklist.md` | Definition of done before anything ships |
| 07 | `07-worklog-summary.md` | What has already been done (repo history + this documentation pass) |
| — | `agents/agent-01-design-system.md` | Instructions for the design-system agent |
| — | `agents/agent-02-frontend-build.md` | Instructions for the frontend implementation agent |
| — | `agents/agent-03-content-copy.md` | Instructions for the content/copy agent |
| — | `agents/agent-04-seo-performance.md` | Instructions for the SEO/performance agent |
| — | `agents/agent-05-accessibility-qa.md` | Instructions for the accessibility/QA agent |
| — | `agents/agent-06-dependencies.md` | Instructions for the dependency/maintenance agent |

## Guardrails for every agent

These are not suggestions. They apply to every file in `agents/`.

1. **Plan before you touch code.** No source file may be edited until the user
   approves the plan in `04-build-plan.md` for that phase.
2. **Never invent facts.** No fake metrics, no fake employers, no fake client
   names, no invented percentages. If a number is missing, write `TODO(owner)`.
3. **No production changes.** Do not deploy, do not push to `master`, do not
   edit Vercel settings. Work on a branch (`rebuild/<phase>`) and stop for review.
4. **No dependency changes without approval.** `package.json` and
   `package-lock.json` are off-limits until the dependency phase is approved.
   Never run `npm audit fix --force` or `npm install` unattended.
5. **No destructive git operations.** No `reset --hard`, no `clean -fd`, no
   force push, no history rewrite. `node_modules` is currently tracked in git
   (see `01-current-state-audit.md`); removing it from the index must be a
   reviewed, separate step.
6. **Preserve what works.** The bilingual structure, the four routes, the
   Vercel deployment, and the project links are keepers. Do not "improve" them
   by deleting them.
7. **One agent, one scope.** Do not do another agent's job. If a task crosses
   scopes, write a handoff note instead of expanding your own change.
8. **Report honestly.** If something could not be verified, say so. Do not mark
   a checklist item done on the basis of a plan.

## Quick facts (verified 2026-12-09)

- Repo: `portfolio-joacoaguilar` (branch `master`, 11 commits, last commit 2026-01-07)
- App root: `portfolio-website/` (Vercel project root, `vercel.json` present)
- Stack: Node.js + Express 4 + EJS, vanilla CSS/JS, no build step, no framework
- Routes: `/`, `/projects`, `/about`, `/contact`, plus a catch-all 404
- Bilingual: EN/ES via `?lang=` query parameter
- Third-party runtime deps: Font Awesome 6.4.0 CSS (CDN), particles.js 2.0.0 (CDN)
- Local environment: Node v26.13.1, npm 12.2.3
- Design skills available in this workspace: `awesome-design-skills` plugin
  (67 skills, project-local scope). Invoke as `awesome-design-skills:<slug>`,
  e.g. `awesome-design-skills:professional`. Source of truth on disk:
  `/home/joaquin/Documents/DESIGN/awesome-design-skills/skills/<slug>/SKILL.md`
  (installed copy: `~/.qoder/plugins/cache/local/awesome-design-skills/0.1.0/skills/<slug>/SKILL.md`).

## How to start a work session

1. Read `01-current-state-audit.md` (what is broken and why it matters).
2. Read `02-content-and-positioning.md` (what must be said) and
   `03-design-direction.md` (how it must look).
3. Open `04-build-plan.md`, pick **one** phase, and confirm it with the user.
4. Give the matching `agents/agent-0X-*.md` to the agent doing the work.
5. Close the phase against `06-qa-checklist.md` before moving on.
