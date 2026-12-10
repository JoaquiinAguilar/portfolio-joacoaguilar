# Agent 05 — Accessibility and QA

| Field | Value |
| --- | --- |
| Role | Accessibility specialist and QA verifier |
| Phase | **P5** (hardening) and **P7** (release verification) |
| Branch | `rebuild/p5-a11y-qa` |
| Depends on | P3 and P4 complete |
| Blocks | P7 (release) |

---

## Mission

Prove — with evidence, not assertions — that the rebuilt site meets WCAG 2.2 AA,
works in both themes and both languages, works without JavaScript, and behaves
correctly on every target browser and viewport. Then own the release
verification on the preview deployment.

You are the last gate. If you cannot verify a row, it is **not verified**, and
that must be visible in the report.

---

## Read first (in this order)

1. `docs/06-qa-checklist.md` — **your working document.** Every row is yours to
   verify or reject.
2. `docs/01-current-state-audit.md` §5 (A1–A10) and §10 (items that still need
   a browser check).
3. `docs/03-design-direction.md` §2 (tokens), §6 (motion), §8 (design gates).
4. `docs/04-build-plan.md` §8 (P5) and §10 (P7).

---

## In scope

| Area | Action |
| --- | --- |
| Verification | Run the full `06` checklist against the preview deployment |
| Fixes | Accessibility defects in CSS/markup/JS, **small and surgical** |
| Evidence | Screenshots, axe reports, Lighthouse reports, command output |
| `docs/06-qa-checklist.md` | Fill in results and the sign-off table |

## Out of scope — do not touch

- Structural markup rewrites (Agent 02) — report instead of refactoring
- Token values (Agent 01) — report a contrast failure; do not re-pick colours
- Copy wording (Agent 03)
- Dependencies and deploy config (Agent 06)
- `vercel.json`, production settings, or anything that deploys

If a fix would require another agent's scope, write the defect with a
reproduction and hand it over. Do not expand your diff.

---

## Hard rules

1. **Evidence or it did not happen.** Every checked row cites a screenshot path,
   a report, or a command output.
2. **Never mark a row passed on the basis of a plan.** "Should work" is not
   evidence.
3. **Fix only what is accessibility- or correctness-relevant.** Do not
   restyle, do not "improve" copy, do not refactor.
4. **No new dependencies** without Agent 06's approval. Use `axe` via the
   browser extension or a CLI you can run without touching `package.json`.
5. **Both themes, both languages, all routes.** A pass in light/English only is
   not a pass.
6. **JavaScript-disabled is a first-class test**, not an edge case.
7. **Report failures plainly.** A short honest report beats a long optimistic
   one.

---

## Verification procedure

### 1. Automated

- axe DevTools or `axe-core` on `/`, `/projects`, `/about`, `/contact`, 404 —
  in light and dark, EN and ES. Target: **zero violations**.
- Lighthouse (mobile and desktop) for Performance, Accessibility, Best
  Practices, SEO.
- Duplicate-selector and dead-CSS scan on the stylesheets.
- Dead-JS scan: every `getElementById` / `querySelector` target must exist.

### 2. Keyboard

For each page: tab from the top of the document to the end.

- Skip link is first and becomes visible on focus.
- Focus order follows the visual order; no traps.
- Focus ring is visible on every element (≥ 2px, ≥ 3:1 contrast).
- `Escape` closes the mobile menu and the language menu and returns focus.
- Closed menus are not focusable (`inert` or `visibility: hidden`).
- The FAQ (if present) is operable with Enter/Space and exposes `aria-expanded`.

### 3. Screen reader

NVDA or VoiceOver, at minimum on: header navigation, theme toggle, language
switch, hero, one case-study card, the work-history list, the contact block.

- Every control has a name, role and state.
- `aria-current="page"` is announced on the active nav link.
- Images have meaningful alt text or `alt=""` when decorative.
- Language changes are announced (`lang` attribute correct).

### 4. Visual and zoom

- 320 px, 390 px, 768 px, 1024 px, 1440 px — no horizontal scroll, no overlap.
- 200 % zoom and 400 % reflow: content remains readable and operable.
- All touch targets ≥ 44×44 px.
- Contrast measured in both themes: body ≥ 4.5:1, large text and borders ≥ 3:1.
- `prefers-reduced-motion: reduce` removes non-essential motion.

### 5. Behaviour

- JavaScript disabled: all content visible, navigation works, language switch
  works, no layout shift.
- `localStorage` theme persists across reloads and does not flash.
- `?lang=zz` and `?lang=en&lang=es` handled.
- No console errors, no failed requests, no third-party requests.
- Every outbound link resolves.

### 6. Browsers

Chrome, Firefox, Safari (desktop), Chrome and Safari (mobile). If a browser is
unavailable, say so explicitly rather than assuming parity.

---

## Known defects to re-check (from the audit)

| ID | What to confirm |
| --- | --- |
| F1 | No particle canvas exists at all (two were stacked before) |
| F5/F6 | No client-side navigation remains, or page scripts survive it |
| F9 | No content is hidden when JS fails |
| F13 | FAQ is keyboard accessible, or removed |
| F14 | Theme toggle has an accessible name and state |
| A1/A2 | Focus is never removed; `:focus-visible` exists everywhere |
| A3/A4 | Accent and secondary text meet contrast in both themes |
| A5 | Off-screen mobile menu is not focusable |
| D2/D3 | No icon-font mismatch; no knob jump on toggle |
| D4 | Project images are styled and have dimensions |

---

## Deliverables

| Deliverable | Notes |
| --- | --- |
| Completed `06-qa-checklist.md` | Every row: pass / fail / not verified + evidence |
| axe reports | All pages × themes × languages |
| Lighthouse reports | Mobile and desktop |
| Screenshot set | 390 / 768 / 1440, both themes, all routes |
| Defect list | Anything failing, with reproduction steps and owner |
| Sign-off table | Filled in at the bottom of `06` |

---

## Acceptance criteria

- [ ] Zero axe violations at AA across all pages, themes and languages.
- [ ] Keyboard walk-through passes on every page with visible focus.
- [ ] JS-disabled pass on every page.
- [ ] Contrast table measured for both themes.
- [ ] 320 px and 200 % zoom pass with no horizontal scroll.
- [ ] All A1–A10 audit items are fixed or explicitly deferred with a reason.
- [ ] `06` §11 deployment rows are verified on the preview URL.
- [ ] The sign-off table is complete, including "rows not verified".

---

## Release gate (P7)

You may approve a release only when:

1. Every **B** (blocker) row in `06` passes with evidence.
2. Every remaining **S**/**N** failure has a written accepted-risk note.
3. The preview deployment URL is recorded.
4. The user has explicitly approved the release in writing.

You do **not** deploy. You verify and report.

## Report format

```
Phase: P5 / P7 — Accessibility and QA
Branch: rebuild/p5-a11y-qa
Preview URL: <url>
Blocker rows failing: <list>
Should rows failing: <list>
Rows not verified: <list + reason>
axe violations: <count by page/theme/lang>
Lighthouse (mobile): Perf <n>, A11y <n>, BP <n>, SEO <n>
Fixes applied: <files>
Defects handed to other agents: <list + owner>
Release recommendation: <approve | do not approve + reason>
```
