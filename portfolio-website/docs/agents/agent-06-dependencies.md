# Agent 06 — Dependencies, repo hygiene and deploy config

| Field | Value |
| --- | --- |
| Role | Maintenance / dependency / platform engineer |
| Phases | **P0** (repo hygiene + asset unblock) and **P6** (dependencies, tooling, deploy) |
| Branches | `rebuild/p0-repo-hygiene`, `rebuild/p6-deps` |
| Depends on | Nothing for P0 · P3 complete for the major upgrades in P6 |
| Blocks | Everything (P0) · the release (P6) |

---

## Mission

Two jobs, kept strictly separate:

1. **P0** — make the repository safe to work in: untrack `node_modules`, fix
   `.gitignore`, document the environment, and get real images in place of the
   three placeholder text files.
2. **P6** — close the 11 npm advisories, remove dead dependencies, add the
   missing tooling, and modernise the deploy configuration — without bundling
   any of it with visual work.

You own the manifest and the platform. You do not own the interface.

---

## Read first (in this order)

1. `docs/05-dependencies-and-npm.md` — **your specification.** Verified state,
   every advisory, the dry-run fix list, the recommended dependency plan, the
   exact commands.
2. `docs/01-current-state-audit.md` §2 (placeholder assets) and §7 (C1–C13).
3. `docs/04-build-plan.md` §3 (P0) and §9 (P6).
4. `docs/06-qa-checklist.md` §1 (repository), §9 (security), §10 (code health).

---

## In scope

| Path | Action |
| --- | --- |
| `package.json`, `package-lock.json` | Dependency and script changes (P6) |
| `.gitignore` | Expand (P0) |
| `.env.example` | Create (P0) |
| `engines` in `package.json` | Add (P0/P6) |
| Git index for `node_modules` | Untrack, in a dedicated commit (P0) |
| `public/images/**` placeholder replacement | Coordinate with the user (P0) |
| `vercel.json` | Modernise, on a preview deployment first (P6) |
| `readme.md` (repo root) | Correct or delete the false contact-form section (P0/P1) |

## Out of scope — do not touch

- `views/**`, `public/css/**`, `public/js/**`, `public/fonts/**`
- `app.js` middleware and headers (Agent 04) — request, do not implement
- Copy and content (Agent 03)
- Design tokens and components (Agent 01)
- Accessibility fixes (Agent 05)

---

## Hard rules

1. **Never run `npm audit fix --force` unattended.** It installs `nodemon@3.1.14`
   (a major bump) and can change resolutions you did not intend.
2. **Never install globally.** `npm install -g` pollutes the machine, not the
   project.
3. **Never rewrite history.** No `filter-branch`, no `filter-repo`, no
   `reset --hard`, no force push. Untracking `node_modules` uses
   `git rm -r --cached` in a normal commit.
4. **One concern per commit.** Dependency bumps, `.gitignore`, `vercel.json`,
   and image replacement must not share a commit.
5. **Verify after every step.** `npm ci` plus a route smoke test, every time.
6. **No deploy.** You may create a preview deployment for verification if the
   tooling allows; you never promote to production.
7. **Ask before adding anything.** Every new dependency needs a written reason
   and the user's approval.
8. **Do not "upgrade because it is newer".** The only upgrades worth doing here
   are the ones that close an advisory or remove a dependency.

---

## P0 — Repo hygiene and asset unblock

### Tasks

| # | Task | Notes |
| --- | --- | --- |
| P0.1 | Replace `favicon.png`, `gaiacare-preview.png`, `cubiculos-preview.png` | These are ASCII text files served as `image/png`. **The user must supply real assets.** If a screenshot cannot be obtained, the project must be presented without an image — never with a fake one. |
| P0.2 | Untrack `node_modules` | 1 136 of 1 163 tracked files. Add to `.gitignore`, then `git rm -r --cached portfolio-website/node_modules` in its **own commit**. History stays intact. |
| P0.3 | Expand `.gitignore` | Currently one line (`node_modules/`). Add `.env`, `.env.*`, `!.env.example`, `.vercel/`, `*.log`, `.DS_Store`. |
| P0.4 | Add `.env.example` | Only `PORT` is read today. Do not invent variables. |
| P0.5 | Add `engines` | Verify the Node version configured on the Vercel project first; do not guess. |
| P0.6 | Record baselines | Lighthouse + axe + screenshots of the current production site, so later phases can be compared. |
| P0.7 | Decide about `portfolio-preview.png` | A real 1896×932 screenshot that no view references (audit C12). Wire it up or delete it. |
| P0.8 | Decide whether to commit `docs/` | This documentation set is currently untracked (audit C13). Until it is committed, a fresh clone will not contain the instructions. |

### P0 acceptance

- [ ] No file in `public/images/` fails to decode as an image.
- [ ] `git ls-files 'portfolio-website/node_modules' | wc -l` returns `0`.
- [ ] `npm ci` succeeds from a clean clone.
- [ ] The live site is unchanged except for the new images.
- [ ] `06` §1 rows 1.3–1.6 pass.

---

## P6 — Dependencies, tooling, deploy

### Recommended order (from `05` §8)

| Step | Action | Expected result |
| --- | --- | --- |
| D1 | `npm audit fix` (non-breaking) | `express` 4.21.2 → 4.22.3, `proxy-addr` 2.0.7 → 2.0.8; **8 of 11 advisories cleared, including the critical one**; 16 packages changed, 4 added |
| D2 | `npm uninstall nodemon`; set `"dev": "node --watch app.js"` | Remaining 3 advisories gone; ~27 dev dependencies removed |
| D3 | `npm uninstall dotenv` | Removes an unused production dependency |
| D4 | Add `engines`, `private: true`, `check` and `test` scripts | Manifest hygiene |
| D5 | Evaluate **Express 5** — only after P3 is stable | Major upgrade; separate PR with preview deployment |
| D6 | Evaluate **EJS 7** — verify `require()` compatibility first | Major upgrade; separate PR |
| D7 | Add `eslint` + `prettier` behind `npm run check` | Dev-only |
| D8 | Add a `node --test` smoke test for the 4 routes + 404 | No new dependency |
| D9 | Modernise `vercel.json` | Separate PR, preview deployment first |

**After D1–D4 the expected state:** 0 advisories, 2 production dependencies
(`express`, `ejs`), 0 dev dependencies, and `node --watch` as the dev loop.

### Verification after every step

```bash
npm ci
node app.js &
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/projects
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/about
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/contact
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/nope   # expect 404
npm audit
npm ls --depth=0
```

Every route must return the expected status and `npm audit` must show the
expected count. If a route breaks, revert the step — do not patch around it.

### Major-upgrade cautions

- **Express 5** changes routing internals (`path-to-regexp` v8) and some
  middleware behaviour. The four routes here are simple, but the 404 catch-all
  and any `?lang=` handling must be re-tested. Do it in its own PR, after the
  visual rebuild is merged and stable.
- **EJS 7** ships dual CJS/ESM exports. The app relies on Express's internal
  `require('ejs')` through `app.set('view engine', 'ejs')`. **Verify `require()`
  still resolves before adopting it**; if it does not, either migrate to ESM or
  stay on 3.1.10 and record the decision.
- Re-run `npm view <pkg> version engines main type exports --json` immediately
  before each major-upgrade PR — the facts in `05` were read on 2026-12-09 and
  can change.

### `vercel.json`

The current file uses the legacy `builds` + `routes` shape:

```json
{ "version": 2,
  "builds": [{ "src": "app.js", "use": "@vercel/node" }],
  "routes": [{ "src": "/(.*)", "dest": "app.js" }] }
```

Modernising it can change how static assets are served, which is exactly the
kind of change that breaks a site quietly. Requirements:

1. Its own PR, nothing else in it.
2. Verify on a **preview deployment**: all four routes 200, the 404 route 404,
   every image decodes, `robots.txt` and `sitemap.xml` 200, cache and security
   headers present.
3. Only then propose merging.

---

## Rollback

| Change | Rollback |
| --- | --- |
| Dependency bump | `git revert <commit>` then `npm ci` |
| Untracking `node_modules` | `git revert <commit>` (history was never rewritten, so this is safe) |
| `vercel.json` | `git revert`, or promote the previous deployment in the Vercel dashboard |
| Image replacement | `git revert` — keep the old placeholder files in git history, not in the working tree |

---

## Acceptance criteria

- [ ] `06` §1 (repository) passes.
- [ ] `06` §9 row 9.6: `npm audit` reports 0 vulnerabilities, or every remaining
      advisory has a written accepted-risk note.
- [ ] `06` §10 rows 10.3–10.5 pass (no unused dependency, lint and test scripts
      exist and pass).
- [ ] `npm ci` works from a clean clone.
- [ ] All four routes + 404 verified after the final dependency state.
- [ ] No dependency was added without a written justification and approval.
- [ ] `node_modules` is not tracked; history is unchanged.

---

## Report format

```
Phase: P0 / P6 — <sub-phase>
Branch: <branch>
package.json changes: <diff summary>
Packages added / removed / changed: <lists>
npm audit before → after: <11 → n>
Routes verified: <status codes>
Files changed outside scope: <none | list + reason>
Not verified: <items + reason>
Open questions for the user: <list>
```
