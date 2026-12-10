# 04 — Build plan

**Status: proposal. Nothing here has been executed.** No source file, dependency,
or deployment changes were made in this documentation pass. Every phase below
needs the user's explicit approval before an agent starts it.

This plan turns `01-current-state-audit.md` (what is broken),
`02-content-and-positioning.md` (what must be said) and
`03-design-direction.md` (how it must look) into ordered, reviewable work.

---

## 1. Working rules for the whole rebuild

| Rule | Meaning |
| --- | --- |
| One phase at a time | A phase is not started until the previous one is reviewed and merged. |
| One branch per phase | `rebuild/p0-repo-hygiene`, `rebuild/p1-content`, … Never commit to `master`. |
| No deploy from a phase branch | Production is only touched by a deliberate, user-approved release. |
| Smallest safe step | Prefer a change that can be reverted with one `git revert`. |
| Evidence over claims | A phase is done when `06-qa-checklist.md` items are checked with evidence, not when the code "looks right". |
| Content before pixels | If the copy is not approved, design work is wasted. |
| Assets before polish | The three placeholder "images" block every visual judgement (audit §2). |

### Branch and review flow

```
master ──● (untouched production)
          └── rebuild/p0-repo-hygiene ── PR ── review ── merge
                 └── rebuild/p1-content ── PR ── review ── merge
                        └── rebuild/p2-design-system ── …
```

Each PR description must state: phase, files touched, audit IDs addressed,
QA items verified, and anything deliberately left out.

---

## 2. Phase overview

| Phase | Name | Agent | Blocks | Risk |
| --- | --- | --- | --- | --- |
| P0 | Repo hygiene & asset unblock | agent-06 + user | everything | Low (no runtime change) |
| P1 | Content & copy | agent-03 | P2, P3 | Low |
| P2 | Design system (tokens, type, components) | agent-01 | P3 | Low |
| P3 | Frontend rebuild of the four pages | agent-02 | P4, P5 | **High** (rewrites most files) |
| P4 | SEO, performance, headers | agent-04 | P5 | Medium |
| P5 | Accessibility & QA hardening | agent-05 | P6 | Medium |
| P6 | Dependencies, tooling, deploy config | agent-06 | release | **High** (major upgrades) |
| P7 | Release & post-launch checks | agent-05 + user | — | Medium |

P0 and P1 can run in parallel. P2 can start as soon as P0's asset blocker is
resolved. P4 and P5 can overlap once P3 is stable. P6 is independent of the
visual work but must not be merged at the same time as P3.

---

## 3. P0 — Repo hygiene and asset unblock

**Goal:** make the repository safe to work in and remove the things that make
any design review meaningless. No behaviour change on the live site.

### Tasks

| # | Task | Evidence / notes |
| --- | --- | --- |
| P0.1 | Replace the three placeholder files with real assets | `public/images/favicon.png`, `gaiacare-preview.png`, `cubiculos-preview.png` are ASCII text (audit §2). **User must supply real screenshots.** If a screenshot cannot be obtained, the project must not use an image at all — use a text-only case study instead of a fake image. |
| P0.2 | Untrack `node_modules` | 1 136 of 1 163 tracked files are `node_modules`. Proposed: add `node_modules/` to `.gitignore`, then `git rm -r --cached node_modules` in a **dedicated commit**, reviewed separately. History is **not** rewritten. |
| P0.3 | Expand `.gitignore` | Currently one line. Add `node_modules/`, `.env`, `.env.*`, `!.env.example`, `.vercel/`, `*.log`, `.DS_Store`. |
| P0.4 | Add `.env.example` | Only `PORT` is read today (`app.js:6`). Document it; do not invent variables. |
| P0.5 | Add `engines` to `package.json` | Pin the Node range actually used (Vercel runtime must match). Verify against the Vercel project's Node version before writing a value. |
| P0.6 | Snapshot the current production behaviour | Record Lighthouse/axe baselines and screenshots of the live site so later phases can be compared. |

### Acceptance criteria

- No `.png` in `public/images/` fails to decode as an image.
- `git ls-files | wc -l` is far below 1 163 and `node_modules` is not tracked.
- `npm ci` succeeds from a clean clone.
- The live site is byte-for-byte unchanged except for the new images.

### Explicitly out of scope

- Any change to routes, views, CSS, or JS.
- Rewriting git history (no `filter-branch`, no `filter-repo`, no force push).

---

## 4. P1 — Content and copy

**Goal:** have approved, hireable text for every page before any pixel moves.

### Tasks

| # | Task | Notes |
| --- | --- | --- |
| P1.1 | Resolve the 16 `TODO(owner)` items in `02-content-and-positioning.md` §5 | Availability, CV PDF, English level, contract type, NDA constraints, per-project outcomes, education. **User input required — an agent must not guess.** |
| P1.2 | Choose one hero headline | `02` §2.2 options A/B/C. One only. |
| P1.3 | Write the home page copy | Headline, sub-line, 3 proof points, availability, CTAs, 2–3 selected case studies, capability list. |
| P1.4 | Write one case study per project | Use the template in `02` §4.2. Decide case study vs code sample per project. |
| P1.5 | Write the work-history section | 3 roles, reverse chronological, 3–4 bullets each, from `02` §1. |
| P1.6 | Write the recruiter FAQ | `02` §4.4 questions only. |
| P1.7 | Delete the anti-positioning copy | Skill bars, "currently learning", "What I'm Learning", "Goals", generic FAQ. |
| P1.8 | Full Spanish translation | Human-quality ES for every string, not a machine pass (`02` §2.5). |
| P1.9 | Extract strings out of the templates | Today every string is an inline ternary in the EJS. Move to a single `locales/en.json` + `locales/es.json` (or a small `i18n.js` module) so copy can be reviewed without touching markup. |

### Acceptance criteria

- Zero `TODO(owner)` markers remain in shipped copy.
- No number, employer, or outcome appears that is not in `02` §1.
- Every claim in the hero is defensible in an interview.
- EN and ES have the same keys; no string is English-only in the Spanish build.
- The word "passionate", "robust", "seamless", "amazing" does not appear
  (`03` §7 rule 11).

### Deliverable

`content/` (or `locales/`) files plus a short diff summary of what was removed
and why. No markup changes in this phase.

---

## 5. P2 — Design system

**Goal:** a token layer, a type system, and the small component set from
`03-design-direction.md` §4 — proven in isolation before pages are rebuilt.

### Tasks

| # | Task | Notes |
| --- | --- | --- |
| P2.1 | Invoke the design skills | `awesome-design-skills:professional` (method) + `awesome-design-skills:minimal` (restraint). Record the `03` §1 brand deviation in the commit message. |
| P2.2 | Create `public/css/tokens.css` | Light + dark token blocks exactly as `03` §2. No raw hex anywhere else. |
| P2.3 | Self-host the fonts | Inter (400/500/600/700) + Inconsolata, `woff2`, `font-display: swap`, metric-matched fallback, `public/fonts/`. Fixes audit D1. |
| P2.4 | Write `public/css/base.css` | Reset, fluid type scale, focus-visible ring, skip link, container, grid, reduced-motion block. |
| P2.5 | Write `public/css/components.css` | Only the inventory in `03` §4: button, header, theme toggle, language switch, hero, case-study card, capability group, work-history entry, credential card, contact block, footer. |
| P2.6 | Build a component sandbox | A static page (e.g. `public/styleguide.html`, not linked from the site) showing every component in both themes at 390/768/1440. This is the review artifact. |
| P2.7 | Measure contrast | Every token pair measured; body ≥ 4.5:1, large text ≥ 3:1, borders ≥ 3:1. Fix audit A3/A4. |
| P2.8 | Decide the icon strategy | Inline SVG set or self-hosted subset. Font Awesome CDN is dropped (audit D12). |

### Acceptance criteria

- Every `03` §8 design QA gate has evidence.
- The sandbox renders correctly in both themes with JavaScript disabled,
  except the theme toggle itself.
- No component uses a value outside the token block.
- The anti-vibecode list (`03` §7) is checked item by item and passes.

### Out of scope

- Page layouts (that is P3).
- Any animation beyond hover/focus state changes.

---

## 6. P3 — Frontend rebuild

**Goal:** rebuild the four pages on top of P1 content and P2 tokens. This is
the phase that removes the "vibecoded" surface.

### Tasks

| # | Task | Audit IDs addressed |
| --- | --- | --- |
| P3.1 | Rewrite `views/partials/header.ejs` | S1–S7 (per-page title/meta), A1/A2 (focus), F14 (theme toggle name), D12 (no CDN) |
| P3.2 | Rewrite `views/partials/footer.ejs` | D12, footer content rule in `03` §4 |
| P3.3 | Rewrite `views/index.ejs` | D13, D14, F9 |
| P3.4 | Rewrite `views/projects.ejs` | D4 (image styling), D13 |
| P3.5 | Rewrite `views/about.ejs` | D8 (`<br>` layout), D9 (inline styles), D10 (skill bars) |
| P3.6 | Rewrite `views/contact.ejs` | F11 (no form), F13 (FAQ keyboard) |
| P3.7 | Rewrite `views/404.ejs` | inline `<style>` block inside `<main>` |
| P3.8 | Replace `public/css/style.css` + `aditional.css` with the P2 files | D5, D6, D7 |
| P3.9 | Delete `animation.js`, `particles-config.js`, `spa.js` | F1–F10, D11 |
| P3.10 | Rewrite `main.js` as a small, single-purpose module | F4, F6, F7, F8 |
| P3.11 | Implement the theme toggle as a real `<button aria-pressed>` | F4, F14, D3 |
| P3.12 | Implement the language switch so it works without JS | F7, F8, F12 |
| P3.13 | Add a skip link and `scroll-margin-top` for the fixed header | A-list |
| P3.14 | Add the real contact mechanism | Email + copy button at minimum. A form only if a backend exists (decision in P1). |

### Decisions that must be made before P3 starts

1. **Keep or drop the client-side SPA?** Recommendation: **drop it.** It is the
   root cause of F5–F8 and it buys nothing on a 4-page site. Full page loads
   with proper caching are faster to reason about and easier to verify.
2. **Keep `?lang=` query parameter i18n?** Recommendation: keep the mechanism
   but validate the value (`en`/`es` only) and add `hreflang` + `lang`
   correctness. Alternative: `/es/...` prefix routes (better SEO, more work).
3. **Contact form or email-only?** A form requires a backend, spam protection,
   and an email provider. Email + copy button is the lower-risk default.

### Acceptance criteria

- The site works with JavaScript disabled, except the theme toggle.
- No console errors, no 404 requests, no external CDN requests.
- All four pages share one header/footer partial with correct `aria-current`.
- Every audit item in the F and D lists is either fixed or explicitly deferred
  with a reason in the PR.

### Risk

This phase rewrites most of the frontend. It must be reviewed page by page, not
as one giant diff. Suggested PR split: (a) CSS system + partials, (b) home,
(c) projects, (d) about + contact + 404.

---

## 7. P4 — SEO, performance, headers

**Goal:** make the site findable and fast, and stop it from being an easy target.

### Tasks

| # | Task | Audit IDs |
| --- | --- | --- |
| P4.1 | Per-page `<title>` and meta description | S1 |
| P4.2 | Canonical URL + `hreflang` for EN/ES | S2 |
| P4.3 | Open Graph + Twitter card tags with a real 1200×630 image | S3 |
| P4.4 | `public/robots.txt` and `public/sitemap.xml` (both currently 404) | S4 |
| P4.5 | JSON-LD: `Person`, `WebSite`, and `CreativeWork`/`SoftwareSourceCode` per project | S5 |
| P4.6 | Semantic headings: exactly one `h1` per page, no skipped levels | S6 |
| P4.7 | Security headers (`X-Content-Type-Options`, `Referrer-Policy`, `X-Frame-Options` or CSP `frame-ancestors`, a conservative CSP) | C-list |
| P4.8 | Cache headers for static assets (immutable for hashed files, short for HTML) | C-list |
| P4.9 | `app.set('trust proxy', 1)` if the app sits behind Vercel's proxy | C-list |
| P4.10 | Convert images to WebP, explicit `width`/`height`, `loading="lazy"` below the fold, `fetchpriority="high"` on the hero image | performance |
| P4.11 | Remove the loading overlay and any render-blocking script | F9, performance |
| P4.12 | Validate `?lang=` (`en`/`es` only) and return 400 or fall back cleanly | F12 |

### Acceptance criteria

- `robots.txt` and `sitemap.xml` return 200.
- Lighthouse SEO = 100, Performance ≥ 95 on the home page (mobile).
- LCP < 2.5 s, CLS < 0.1, INP < 200 ms on the home page.
- No third-party request on any page.
- Rich-results test passes for the `Person` schema.

---

## 8. P5 — Accessibility and QA hardening

**Goal:** prove the rebuild meets WCAG 2.2 AA and works everywhere.

### Tasks

| # | Task |
| --- | --- |
| P5.1 | Keyboard walk-through of every page: tab order, visible focus, no traps, Escape closes the mobile menu and the language menu |
| P5.2 | Screen-reader pass (NVDA or VoiceOver) on header, hero, case studies, FAQ, contact |
| P5.3 | axe DevTools / `axe-core` run on all four pages, both themes, zero violations |
| P5.4 | Contrast re-measure in both themes after P3 |
| P5.5 | 200% zoom and 320px-wide reflow check |
| P5.6 | `prefers-reduced-motion` verification |
| P5.7 | Cross-browser check: Chrome, Firefox, Safari, mobile Chrome, mobile Safari |
| P5.8 | Both languages, both themes, all four routes + 404 |
| P5.9 | Fix A1–A10 from the audit; verify A5 (off-screen menu must be `inert`/`visibility: hidden`) |
| P5.10 | Write the results into `06-qa-checklist.md` with evidence |

### Acceptance criteria

- Zero axe violations at AA.
- Every interactive element is reachable and operable by keyboard with a
  visible focus ring.
- No content is hidden when JavaScript is disabled.
- The 44×44px minimum target size holds for all controls.

---

## 9. P6 — Dependencies, tooling, deploy config

**Goal:** close the security findings and modernise the toolchain. Full detail
and exact commands live in `05-dependencies-and-npm.md`; this section is only
the sequencing.

### Tasks

| # | Task | Risk |
| --- | --- | --- |
| P6.1 | Non-breaking audit fix (`express` 4.22.3 chain) — clears the critical `proxy-addr` finding and 8 of the 11 advisories | Low |
| P6.2 | Replace `nodemon` with `node --watch` and remove the dev dependency — clears the remaining 3 advisories without a major upgrade | Low |
| P6.3 | Remove the unused `dotenv` dependency or actually use it | Low |
| P6.4 | Decide on Express 5 (major) — only after P3 is stable | **High** |
| P6.5 | Decide on EJS 7 (major, dual CJS/ESM exports) — only after P3 is stable | **High** |
| P6.6 | Add lint/format (`eslint`, `prettier`) and a `check` script | Low |
| P6.7 | Add a smoke test (`node --test`) for the four routes + 404 | Low |
| P6.8 | Modernise `vercel.json` (legacy `builds` + `routes` → current config) — verify on a preview deployment first | **High** |
| P6.9 | Optional hardening deps: `helmet`, `compression`, `express-rate-limit` (only if a form is added) | Low |

### Sequencing rule

P6.1–P6.3 are safe and should ship early (they are also the only security
findings). P6.4, P6.5 and P6.8 must each be their own PR with a preview
deployment, and must not be bundled with visual changes.

---

## 10. P7 — Release and post-launch

| # | Task |
| --- | --- |
| P7.1 | Preview deployment from the release branch; full `06-qa-checklist.md` pass on the preview URL |
| P7.2 | User approves; merge to `master` |
| P7.3 | Production deploy, then re-verify: status codes, images decode, robots/sitemap, headers, Lighthouse |
| P7.4 | Submit `sitemap.xml` in Google Search Console; request re-indexing of the four URLs |
| P7.5 | Update LinkedIn/GitHub profile links if the URL or CV changed |
| P7.6 | Keep the old design recoverable: tag the pre-rebuild commit (`git tag pre-rebuild`) before merging |

### Rollback

- `git tag pre-rebuild` on the last commit before P3 merges.
- Any phase can be reverted with `git revert <merge-commit>` because phases are
  separate PRs.
- Vercel keeps previous deployments; a rollback is a one-click promote in the
  dashboard. Do not rely on that as the only rollback path.

---

## 11. Definition of done (whole rebuild)

The rebuild is finished when **all** of the following are true:

1. Every phase above is merged and reviewed.
2. `06-qa-checklist.md` is fully checked with evidence.
3. Zero `TODO(owner)` markers remain in shipped content.
4. `npm audit` reports 0 vulnerabilities, or every remaining one has a written
   accepted-risk note.
5. The site renders correctly with JavaScript disabled (except the theme
   toggle) and in both themes and both languages.
6. No external CDN dependency remains.
7. The hero makes the three proof points from `02` §2.3 visible above the fold
   on a 1440×900 viewport.
8. The user has reviewed and approved the final result page by page.

---

## 12. What must never happen in this rebuild

- Inventing metrics, employers, clients, or testimonials.
- Shipping the `professional` skill's yellow "electronics shop" brand
  (`03` §1).
- Re-adding particles, scroll-reveal, or a loading overlay.
- Re-adding skill percentage bars.
- Committing to `master` directly, or force-pushing.
- Running `npm audit fix --force` unattended.
- Rewriting git history to remove `node_modules`.
- Deploying a phase branch to production.
