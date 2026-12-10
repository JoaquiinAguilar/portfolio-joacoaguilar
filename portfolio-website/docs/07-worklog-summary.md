# 07 — Worklog: what has been done

This is the "where things stand" file. It covers (A) the history of the
portfolio repository, (B) what the code base contains today, (C) what this
documentation pass produced, (D) the decisions already made, (E) what was
deliberately **not** done, and (F) what is waiting on you.

Everything here was verified on 2026-12-09 by reading the repository, running
read-only commands, and fetching the production site.

---

## A. Repository history

Repository: `portfolio-joacoaguilar` · remote
`https://github.com/JoaquiinAguilar/portfolio-joacoaguilar.git` · branch
`master` (also `origin/secondary-test`) · 11 commits.

| Date | Commit | Message |
| --- | --- | --- |
| 2025-04-12 | `a27addb` | V1.0 |
| 2025-04-12 | `bdffe91` | V1.0 |
| 2025-04-12 | `a819161` | Update readme.md |
| 2025-04-12 | `e70f60a` | V1.1 |
| 2025-04-12 | `b95a326` | min changes for vercel server |
| 2025-04-12 | `18ef821` | Merge branch 'master' of the GitHub repo |
| 2025-04-12 | `e78e683` | min changes, add image of django project |
| 2025-04-19 | `647504c` | accent color updated, fixed some colors causing in dark mode invisible |
| 2025-04-19 | `8ef9e23` | added links to live demo of django project and live demo into index and projects page |
| 2025-04-19 | `add4b75` | Merge pull request #1 from `secondary-test` |
| 2026-01-07 | `c53c88d` | Added new things and updated some info ← **current HEAD** |

**Read of that history:** the site was built in two bursts — an initial V1.0/V1.1
in April 2025 with Vercel wiring, a small colour/demo-link pass two weeks later,
and then a single update in January 2026. There has been no structural work
since. That is consistent with the audit: the architecture is the original one,
and the "vibecoded" look comes from the original template choices, not from
later drift.

The commit messages above are the only record of intent; the diffs were not
reconstructed for this file. Treat them as labels, not as documentation of what
changed.

---

## B. What exists today

### Hand-written code — 3 467 lines across 18 files

| File | Lines | Role |
| --- | --- | --- |
| `public/css/style.css` | 1 205 | Main stylesheet (tokens, layout, components, theme switch) |
| `views/about.ejs` | 381 | About page (skill bars, goals, certifications) |
| `public/css/aditional.css` | 340 | Second stylesheet (FAQ, contact, learning grid) |
| `views/index.ejs` | 230 | Home page |
| `public/js/main.js` | 232 | Language, dropdown, mobile menu, theme, scroll reveal |
| `views/projects.ejs` | 196 | Projects page |
| `views/contact.ejs` | 182 | Contact page + FAQ |
| `public/js/animation.js` | 141 | First particles.js init + dead theme listeners |
| `views/partials/header.ejs` | 123 | `<head>`, nav, theme + language controls |
| `public/js/particles-config.js` | 113 | Second (duplicate) particles.js init |
| `public/js/spa.js` | 80 | Client-side navigation that swaps `<main>` |
| `views/404.ejs` | 62 | 404 page with an inline `<style>` block |
| `views/partials/footer.ejs` | 51 | Footer + CDN scripts |
| `routes/index.js` | 36 | Four GET routes |
| `app.js` | 34 | Express app, static files, 404 handler |
| `package.json` | 26 | Manifest |
| `public/js/faq.js` | 21 | FAQ click handlers |
| `vercel.json` | 14 | Legacy `builds` + `routes` config |

### Assets

| File | Reality |
| --- | --- |
| `public/images/api-rest.png` | Real screenshot, 1920×644, ~120 KB — **used** |
| `public/images/ecuaciones-preview.png` | Real screenshot, 1920×1080, ~227 KB — **used** |
| `public/images/portfolio-preview.png` | Real screenshot, 1896×932 — **never referenced** (audit C12) |
| `public/images/gaiacare-preview.png` | **ASCII text placeholder**, 81 B — used by a project card |
| `public/images/cubiculos-preview.png` | **ASCII text placeholder**, 82 B — used by a project card |
| `public/images/favicon.png` | **ASCII text placeholder**, 74 B — used as the favicon |

### Repository shape

| Metric | Value |
| --- | --- |
| Tracked files | 1 163 |
| Of those, `node_modules` | **1 136** (97.7 %) |
| Real source files | 27 |
| `.git` size | 2.1 MB |
| Working tree size | 11 MB |
| `docs/` (this folder) | **untracked** — see audit C13 |

---

## C. What this documentation pass produced

Nothing in the application was modified. The deliverable is this folder.

| File | What it gives you |
| --- | --- |
| `README.md` | Orientation, guardrails, doc map, how to start a session |
| `01-current-state-audit.md` | 60+ findings with `file:line` evidence: functional, design, accessibility, SEO, code health, content, performance |
| `02-content-and-positioning.md` | Your real experience as the content source of truth, new information architecture, copy templates, and the open `TODO(owner)` list |
| `03-design-direction.md` | Token set, typography, layout, component inventory, imagery and motion rules, 14 anti-vibecode rules, design QA gates |
| `04-build-plan.md` | Eight ordered phases with owners, acceptance criteria, branch strategy, rollback, definition of done |
| `05-dependencies-and-npm.md` | Verified npm state, all 11 advisories with fix paths, the non-breaking fix list, unused/removed/added dependency decisions, exact commands |
| `06-qa-checklist.md` | ~100 checkable rows across process, function, content, design, accessibility, SEO, performance, browsers, security, code health, deploy |
| `07-worklog-summary.md` | This file |
| `agents/agent-01-design-system.md` … `agents/agent-06-dependencies.md` | One instruction file per agent role, each with scope, read-first list, rules, deliverables, and acceptance criteria |

### Verification actually performed

| Check | Result |
| --- | --- |
| Production asset fetch (4 URLs) | 3 placeholders served as `image/png` at 74–82 B; `api-rest.png` is a real 120 KB image |
| `robots.txt`, `sitemap.xml` on production | Both **404** |
| Production `/contact` markup | No `<form>` element exists |
| CSS class/selector scan | `project-image-thumbnail` has no rule; 33 duplicated selectors; dead contact-form CSS |
| JS target scan | Handlers bound to `#contact-form`, `#theme-toggle`, `#mobile-theme-toggle` — none exist |
| `npm outdated` | 4 packages behind (express, ejs, dotenv, nodemon) |
| `npm audit` / `--json` | 11 advisories: 1 critical, 9 high, 1 moderate; 87 prod / 27 dev / 113 total deps |
| `npm audit fix --dry-run` | Would change 16 packages and add 4, clearing 8 advisories including the critical one |
| Dependency usage grep | `dotenv` declared but never required |
| Git inventory | 1 163 tracked files, 1 136 of them `node_modules` |
| Design skill inspection | `professional` ships an "Electronics shop" brand and a `#FECE14` palette → documented as a mandatory deviation; `minimal` palette adopted |

---

## D. Decisions already made (with you)

| Decision | Choice |
| --- | --- |
| Design direction | `awesome-design-skills:professional` for method + `awesome-design-skills:minimal` for restraint and palette |
| Brand override | The `professional` skill's yellow "electronics shop" identity is **not** shipped; the `minimal` palette is used instead |
| Content source of truth | Your CV: 3B Tecnologias Aplicadas (Jan–Aug 2026), CENTER AI (Aug–Dec 2025), xenio.mx (May–Aug 2025), plus the Azure AI Fundamentals credential |
| Positioning | Full-stack engineer with shipped mobile + Django/SAT + AWS/Azure AI work — not a student "currently learning" |
| Docs location | `portfolio-website/docs/` |
| Scope of this pass | Markdown and plans only; no code, dependency, or deploy changes |
| Design skills | The `awesome-design-skills` plugin (67 skills) is installed project-local and enabled; invoke as `awesome-design-skills:<slug>` |

---

## E. What was deliberately NOT done

| Not done | Why |
| --- | --- |
| No source file edited | You asked for MD files and plans only |
| No `npm install`, `npm update`, or `npm audit fix` | Dependency changes need your approval; the commands are documented in `05` §12 |
| No deploy, no push, no branch change | Production must stay untouched until you approve a phase |
| No `git rm` of `node_modules` | Removing 1 136 files from the index is a reviewed, separate step (P0.2) |
| No placeholder images replaced | Real screenshots can only come from you (P0.1) |
| No invented metrics or outcomes | Every unknown is marked `TODO(owner)` |
| No browser-driven visual QA | Findings marked "needs browser check" in `01` §10 remain open |
| No Express 5 / EJS 7 migration | Major upgrades deferred until after the rebuild (P6.4/P6.5) |

---

## F. What is waiting on you

These block the rebuild. Nothing else can start well without them.

1. **Real screenshots** for GAIACARE and Cubículos, plus a real favicon — or a
   decision to present those two projects without images (P0.1).
2. **The 16 `TODO(owner)` answers** in `02-content-and-positioning.md` §5:
   availability, CV PDF, English level, contract type, visa/work authorisation,
   NDA constraints on the 3B and CENTER AI work, per-project outcomes, education.
3. **Hero headline choice** (A, B, or C in `02` §2.2).
4. **Three P3 decisions**: keep or drop the client-side SPA (recommended: drop),
   keep `?lang=` or move to `/es/` routes, contact form or email-only.
5. **Approval of the first phase** in `04-build-plan.md` — recommended start:
   P0 (repo hygiene + assets) and P1 (content) in parallel.
6. **Whether to commit `docs/`** to the repository (audit C13). Until it is
   committed, an agent working from a fresh clone will not see these
   instructions.

---

## G. How to resume in a new session

1. Read `README.md` (2 minutes).
2. Skim `01-current-state-audit.md` §11 (severity summary) and §12 (addendum).
3. Open `04-build-plan.md`, pick one phase, confirm it.
4. Hand the matching `agents/agent-0X-*.md` to the agent doing the work.
5. Close the phase against `06-qa-checklist.md` with evidence.
6. Update this file's Part C/F when a phase lands, so the record stays true.
