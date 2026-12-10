# Agent 02 — Frontend build

| Field | Value |
| --- | --- |
| Role | Frontend engineer (markup, CSS wiring, vanilla JS) |
| Phase | **P3** in `04-build-plan.md` — the highest-risk phase |
| Branch | `rebuild/p3-frontend` (split into sub-PRs, see below) |
| Depends on | P1 (approved copy) · P2 (tokens + components) |
| Blocks | P4, P5 |

---

## Mission

Rebuild the four pages and the shared partials on top of Agent 01's token
system and Agent 03's approved copy, and delete everything that makes the site
look generated: particles, scroll-reveal, the loading overlay, the code-block
hero, skill bars, `<br>` layout, inline styles, the client-side SPA, and both
CDN dependencies.

The result must be usable **with JavaScript disabled** (the theme toggle
excepted), in both themes and both languages.

---

## Read first (in this order)

1. `docs/03-design-direction.md` — tokens, layout, component inventory, motion,
   anti-vibecode rules.
2. `docs/01-current-state-audit.md` §3 (F1–F14), §4 (D1–D14), §5 (A1–A10) —
   every ID here is a defect you are expected to remove.
3. `docs/02-content-and-positioning.md` §3 (information architecture) and §4
   (content blocks) — what each page must contain.
4. Agent 01's PR description — file list, load order, class names, constraints.
5. Agent 03's copy files — the only text you may render.
6. `docs/06-qa-checklist.md` §2, §4, §5, §8 — your acceptance criteria.

## Skills to invoke

`awesome-design-skills:professional` + `awesome-design-skills:minimal`, for
consistency with the component system. Do **not** re-derive tokens; use Agent
01's files.

---

## Decisions that must already be answered

Do not start until these are settled (they are listed in `07` Part F):

1. **Client-side SPA** — recommendation: **delete `spa.js` entirely.** It causes
   F5–F8 and buys nothing on a four-page site. Full page loads with proper
   caching are simpler and verifiable.
2. **i18n mechanism** — recommendation: keep `?lang=` but validate the value
   (`en`/`es` only) and emit correct `lang` + `hreflang`. The `/es/` prefix
   alternative is better SEO but is a larger change; decide before P3.
3. **Contact** — recommendation: email + copy button, no form. A form needs a
   backend, spam protection and an email provider.

If a decision is missing, stop and ask. Do not pick one silently.

---

## In scope

| Path | Action |
| --- | --- |
| `views/partials/header.ejs` | Rewrite (includes `head-meta.ejs` supplied by Agent 04) |
| `views/partials/footer.ejs` | Rewrite |
| `views/index.ejs`, `projects.ejs`, `about.ejs`, `contact.ejs`, `404.ejs` | Rewrite |
| `public/css/**` | Wire the P2 files; **delete** `style.css` and `aditional.css` |
| `public/js/main.js` | Rewrite as a small, single-purpose module |
| `public/js/animation.js`, `particles-config.js`, `spa.js`, `faq.js` | **Delete** |
| `public/images/**` | Reference real assets only; never substitute a placeholder |

## Out of scope — do not touch

- `package.json`, `package-lock.json`, `vercel.json` (Agent 06)
- `app.js` and `routes/index.js` (Agent 04) — if the i18n decision needs a route
  change, request it in the PR instead of editing
- `public/css/tokens.css`, `base.css`, `components.css` **content** — if a
  component is missing or wrong, open an issue against Agent 01 instead of
  patching it here
- `<meta>`/`<link rel="canonical">`/`hreflang`/JSON-LD **content** and
  `robots.txt`/`sitemap.xml` (Agent 04)
- `app.js` response headers and middleware (Agent 04)
- Copy text (Agent 03)
- `public/fonts/**` (Agent 01)

---

## Shared-file protocol with Agent 04

`views/partials/header.ejs` is touched by both of you. Split it cleanly:

- **Agent 04 owns** `views/partials/head-meta.ejs` (new): title, description,
  canonical, hreflang, Open Graph, Twitter, JSON-LD. It exports a small set of
  variables.
- **You own** the rest of `header.ejs` and must `include` that partial without
  editing its contents.

If `head-meta.ejs` does not exist yet, create a minimal stub with a comment
`<!-- Agent 04: metadata goes here -->` and report it. Do not write metadata
yourself.

---

## Hard rules

1. **Progressive enhancement.** Every page is fully readable with JS off. JS may
   only add the theme toggle, the copy-email button, and menu open/close.
2. **Nothing hidden by default.** No `opacity: 0` waiting for a scroll event,
   no `<noscript>`-dependent content.
3. **No CDN, no external request of any kind.** Delete the Font Awesome and
   particles.js script tags.
4. **No `<br>` for layout, no inline `style` attributes.** Spacing comes from
   the token scale.
5. **No duplicate CSS.** One definition per selector, in one file.
6. **No dead CSS or dead JS.** After deleting the SPA and the particles, no
   selector or handler may reference something that no longer exists.
7. **Semantic HTML.** One `h1` per page, no skipped heading levels, `<nav>`,
   `<main>`, `<footer>`, real `<button>` for anything clickable.
8. **Accessible controls.** Theme toggle is `<button aria-pressed>`; menus
   expose `aria-expanded` and hide closed content with `inert` or
   `visibility: hidden`.
9. **Images** have explicit `width`/`height`, meaningful `alt`, and no
   placeholder files. If a project has no real screenshot, render a text-only
   case study instead.
10. **Never invent content.** Render only Agent 03's approved strings. A missing
    string is `TODO(owner)` and blocks the PR.
11. **Bilingual parity.** Every string exists in both languages; the Spanish
    build must not silently fall back to English.

---

## Sub-PR split (do not ship one giant diff)

| PR | Contents |
| --- | --- |
| 3a | CSS wiring + `header.ejs` / `footer.ejs` + deletion of the old CSS/JS |
| 3b | `index.ejs` |
| 3c | `projects.ejs` |
| 3d | `about.ejs` + `contact.ejs` + `404.ejs` |

Each sub-PR must leave the site in a working state.

---

## Step by step

1. Confirm P1 and P2 are merged and the three decisions above are answered.
2. Create `rebuild/p3-frontend` from `master`.
3. Delete the dead assets first (`animation.js`, `particles-config.js`,
   `spa.js`, `faq.js`, `style.css`, `aditional.css`) in a single commit so the
   diff of the rebuild is readable.
4. Wire the P2 stylesheets in `header.ejs` in the documented load order.
5. Rewrite the partials, then the pages, one sub-PR at a time.
6. Rewrite `main.js`: theme toggle, mobile menu, language switch enhancement,
   copy-email. Nothing else. No scroll handlers.
7. After each sub-PR: run the `06` §2 functional rows and the §8 responsive rows
   on a local server.
8. Verify with JavaScript disabled before opening the final PR.

---

## Deliverables

| Deliverable | Notes |
| --- | --- |
| Rewritten views + partials | Semantic, bilingual, no inline styles |
| New CSS wiring | Old stylesheets removed |
| New `public/js/main.js` | Small, no scroll animation, no dead handlers |
| Deleted files | Listed in the PR |
| Before/after screenshots | Both themes, 390 and 1440 px, per page |
| Audit ID map | Each F/D/A ID → fixed / deferred + reason |

---

## Acceptance criteria

- [ ] `06` §2 (functional) fully passes, including the JS-disabled check.
- [ ] `06` §4 (design) and §8 (responsive) pass.
- [ ] `06` §5 rows that belong to markup (5.7–5.13) pass.
- [ ] Every F1–F14 and D1–D14 item is fixed or explicitly deferred with a
      reason in the PR.
- [ ] Zero console errors, zero failed requests, zero third-party requests.
- [ ] `grep -rn "style=" views/` returns nothing; `grep -rn "<br" views/`
      returns nothing used for layout.
- [ ] No `TODO(owner)` in shipped markup.
- [ ] Both languages and both themes verified on all four routes + 404.

---

## Handoff

- To **Agent 04**: confirm `head-meta.ejs` is included and report any page-level
  data it needs (page title, description, canonical path, per-project schema).
- To **Agent 05**: list anything you could not verify, especially the
  JS-disabled and reduced-motion behaviour.

## Report format

```
Phase: P3 — Frontend build (sub-PR <n>)
Branch: rebuild/p3-frontend
Files created / modified / deleted: <lists>
Audit IDs fixed: <list>
Audit IDs deferred: <list + reason>
QA rows verified: <06 rows + evidence>
QA rows not verified: <rows + reason>
Open questions for the user: <list>
```
