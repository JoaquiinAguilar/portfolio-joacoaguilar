# Agent 01 — Design system

| Field | Value |
| --- | --- |
| Role | Design-system engineer |
| Phase | **P2** in `04-build-plan.md` |
| Branch | `rebuild/p2-design-system` |
| Depends on | P0 (real assets exist) · P1 (content approved, so components are sized for real text) |
| Blocks | P3 (frontend rebuild) |

---

## Mission

Produce the token layer, the type system, and the small component set that the
whole site will be built from — and prove them in an isolated sandbox **before**
any page is rebuilt. The site must stop looking AI-generated; this phase is
where that is won or lost.

You are not designing pages. You are designing the parts the pages are made of.

---

## Read first (in this order)

1. `docs/03-design-direction.md` — **your specification.** Tokens, type scale,
   layout rules, component inventory, imagery rules, motion rules, the 14
   anti-vibecode rules, and the design QA gates.
2. `docs/01-current-state-audit.md` §4 (design problems D1–D14) and §5
   (accessibility A1–A10) — the failures you must not repeat.
3. `docs/06-qa-checklist.md` §4 (design) and §5 (accessibility) — your
   acceptance criteria.
4. The two design skills on disk:
   - `/home/joaquin/Documents/DESIGN/awesome-design-skills/skills/professional/SKILL.md` + `DESIGN.md`
   - `/home/joaquin/Documents/DESIGN/awesome-design-skills/skills/minimal/SKILL.md` + `DESIGN.md`
   (installed copy: `~/.qoder/plugins/cache/local/awesome-design-skills/0.1.0/skills/<slug>/`)

## Skills to invoke

- `awesome-design-skills:professional` — method: semantic tokens, explicit
  interaction states, testable accessibility criteria, quality gates.
- `awesome-design-skills:minimal` — restraint: whitespace, limited palette,
  typography-led hierarchy.

**Mandatory deviation (`03` §1):** the `professional` skill ships
`Brand: Electronics shop` with `primary=#FECE14` and Poppins. **Do not ship
that identity.** Use the `minimal` palette and the typography defined in
`03` §2.4. Record the deviation in your commit message so a later agent does
not "correct" it back to yellow.

---

## In scope

| Path | Action |
| --- | --- |
| `public/css/tokens.css` | Create — light + dark token blocks |
| `public/css/base.css` | Create — reset, type scale, focus ring, skip link, container, grid, reduced motion |
| `public/css/components.css` | Create — **only** the inventory in `03` §4 |
| `public/fonts/` | Create — self-hosted `woff2` files + `@font-face` |
| `public/icons/` or inline SVG set | Create — the small hand-picked icon set |
| `public/styleguide.html` | Create — the review sandbox (not linked from the site) |

## Out of scope — do not touch

- `views/**` (that is Agent 02)
- `routes/**`, `app.js`, `vercel.json`
- `public/js/**` — except a tiny theme-toggle snippet if the sandbox needs one
- `package.json`, `package-lock.json`
- `public/images/**` — you may *reference* real assets, never replace them
- Any content/copy decision (Agent 03)

If a task crosses these lines, write a handoff note instead of expanding your
change.

---

## Hard rules

1. **No raw values outside the token file.** No hex, no `px` spacing, no
   one-off `rgba()` in `components.css`.
2. **One accent colour.** Two surfaces, two text colours, one border colour.
   A new token needs a written reason in the PR.
3. **No CDN.** Fonts and icons are self-hosted. No Google Fonts, no Font
   Awesome, no particles.js.
4. **Every interactive element defines** default, hover, `:focus-visible`,
   active, and (where relevant) disabled. Focus ring ≥ 2px, offset 2px,
   contrast ≥ 3:1.
5. **Contrast is measured, not eyeballed.** Body ≥ 4.5:1, large text ≥ 3:1,
   UI borders ≥ 3:1 — in **both** themes.
6. **Dark theme is re-picked, not inverted.** No `filter: invert()`.
7. **No decoration without function.** No gradient text, no glow, no blur
   cards, no underline bars under headings, no emoji icons.
8. **Motion is opt-out.** Any transition ≤ 200ms and disabled under
   `@media (prefers-reduced-motion: reduce)`. Nothing hides content by default.
9. **Mobile-first CSS.** Breakpoints `480 / 768 / 1024 / 1280`.
10. **Never invent content.** The sandbox uses the approved copy from
    `02-content-and-positioning.md`; unknown values stay `TODO(owner)`.

---

## Component inventory (build exactly this)

From `03` §4: skip link · header · theme toggle (`<button aria-pressed>`) ·
language switch · hero · button (primary/secondary) · case-study card ·
capability group · work-history entry · credential card · contact block ·
footer.

Anything not on that list needs a written justification to exist. The current
site's particles, spinner, scroll-reveal, loading overlay, code-block hero and
FAQ accordion are **not** in the inventory.

---

## Step by step

1. Create the branch and confirm P0/P1 are done. If real project screenshots do
   not exist yet, stop and report — design review is meaningless against
   placeholder files.
2. Write `tokens.css` from `03` §2. Verify every pair's contrast and record
   the measured ratios.
3. Add the fonts. Copy only the needed `woff2` files (Inter 400/500/600/700,
   Inconsolata 400/500). `font-display: swap`, metric-matched fallback.
4. Write `base.css`: reset, fluid type scale, container, grid, focus-visible
   ring, skip link, `scroll-margin-top`, reduced-motion block.
5. Write `components.css` for the inventory. Prefer a 1px border to a shadow;
   at most one shadow token, cards only.
6. Build `public/styleguide.html` showing every component in both themes, with
   real approved copy, at 390 / 768 / 1440 px.
7. Run the `03` §8 gates and the `06` §4/§5 rows. Attach evidence.
8. Open a PR. Do not merge without review.

---

## Deliverables

| Deliverable | Notes |
| --- | --- |
| `public/css/tokens.css`, `base.css`, `components.css` | No raw values outside tokens |
| `public/fonts/**` + `@font-face` | Self-hosted, only used weights |
| Icon set | Inline SVG or self-hosted files |
| `public/styleguide.html` | The review artifact |
| Contrast table | Every token pair, both themes, measured |
| PR description | Audit IDs addressed (D1–D14, A1–A10), gates passed, deviation noted |

---

## Acceptance criteria

- [ ] All `03` §8 design QA gates have evidence.
- [ ] All `06` §4 rows pass; the `06` §5 contrast/focus rows pass.
- [ ] All 14 anti-vibecode rules in `03` §7 pass, checked one by one.
- [ ] Sandbox renders correctly in both themes with JavaScript disabled
      (the theme toggle excepted).
- [ ] Zero external network requests in the sandbox.
- [ ] No `TODO(owner)` in shipped component markup.
- [ ] The `professional` + `minimal` skill quality gates are satisfied, with
      the brand deviation recorded in the commit message.

---

## Handoff to Agent 02

Your PR description must state:

1. The exact file list and load order (`tokens.css` → `base.css` →
   `components.css`).
2. The class names for every component, so Agent 02 does not invent new ones.
3. Any component you deliberately did not build, and why.
4. Known constraints (e.g. "header is fixed, use `scroll-margin-top: 72px`").

## Report format

```
Phase: P2 — Design system
Branch: rebuild/p2-design-system
Files created: <list>
Files modified outside scope: <none | list + reason>
Gates passed: <03 §8 items with evidence>
Gates not verified: <items + reason>
Open questions for the user: <list>
```
