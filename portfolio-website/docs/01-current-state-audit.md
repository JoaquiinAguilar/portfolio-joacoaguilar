# 01 — Current state audit

Everything below was read from the repository at commit `c53c88d` (branch
`master`) and, where marked **production**, verified against
<https://portfolio-joacoaguilar.vercel.app/> on 2026-12-09.

Line references are `file:line` in `portfolio-website/`. Items marked
**needs browser check** were established from code but should be confirmed
visually before being used as acceptance evidence.

---

## 1. What the site is today

| Aspect | Reality |
| --- | --- |
| Runtime | Node.js + Express 4.21.2, server-rendered EJS views, no build step |
| Frontend | Hand-written CSS (2 files, 1 546 lines) + 5 vanilla JS files (587 lines) |
| Pages | `/`, `/projects`, `/about`, `/contact`, catch-all 404 (`routes/index.js:6-35`, `app.js:23-29`) |
| i18n | `?lang=en\|es` query parameter; every string is an inline ternary in the EJS |
| Theme | Light/dark via `data-theme` on `<html>`, persisted in `localStorage` |
| Extras | particles.js background, scroll-reveal animation, client-side "SPA" navigation, FAQ accordion |
| Hosting | Vercel, `vercel.json` with legacy `builds` + `routes` |
| Repo | 11 commits, 2025-04-12 → 2026-01-07; 1 163 tracked files of which **1 136 are `node_modules`** |

Total hand-written code: ~3 427 lines across 20 files.

### What is genuinely good (keep it)

- The bilingual approach is a real differentiator for LATAM/US remote roles.
- Project entries already link to real repos and two live demos
  (`views/projects.ejs:48-53`, `:130-135`).
- The Microsoft credential is linked with a verifiable URL
  (`views/about.ejs:259`).
- Zero-dependency frontend: nothing to build, nothing to break on deploy.
- `app.js` is small and readable; routes are obvious.

---

## 2. Critical: broken assets in production

Three "images" are **plain-text placeholder files** committed as `.png`:

```
public/images/favicon.png            74 B  "This is a placeholder for favicon.png..."
public/images/cubiculos-preview.png  82 B  "This is a placeholder for cubiculos-preview.png..."
public/images/gaiacare-preview.png   81 B  "This is a placeholder for gaiacare-preview.png..."
```

**Production verification** (HTTP `HEAD`-style fetch):

| URL | Status | Content-Type | Bytes |
| --- | --- | --- | --- |
| `/images/gaiacare-preview.png` | 200 | `image/png` | 81 |
| `/images/cubiculos-preview.png` | 200 | `image/png` | 82 |
| `/images/favicon.png` | 200 | `image/png` | 74 |
| `/images/api-rest.png` | 200 | `image/png` | 120 162 |

The server advertises `image/png` (extension-based guess) while the body is
ASCII text, so the browser fails to decode it. Result on the live site: the
GAIACARE and Cubículos project cards (`views/projects.ejs:60`, `:142`) render a
broken image with alt text, and the site has **no favicon**.

Impact: two of four projects look unfinished, and the browser tab shows a
default icon. This is the single most visible "vibecoded" tell.

Also missing: `robots.txt` → 404, `sitemap.xml` → 404.

---

## 3. Functional defects (JavaScript)

| # | Defect | Evidence | Impact |
| --- | --- | --- | --- |
| F1 | **particles.js is initialised twice.** `animation.js` (deferred, in `<head>`) and `particles-config.js` (footer) both call `particlesJS('particles-js', …)` on `DOMContentLoaded`. particles.js 2.0.0 appends a canvas per call. | `public/js/animation.js:7`, `public/js/particles-config.js:8`, `views/partials/header.ejs:44`, `views/partials/footer.ejs:48-49` | Two stacked canvases, double the CPU/GPU work, double the paint. **needs browser check** |
| F2 | **Particle colours never update on theme change.** The listeners target `#theme-toggle` / `#mobile-theme-toggle`, which do not exist; the real inputs are `#theme-toggle-checkbox` / `#mobile-theme-toggle-checkbox`. | `public/js/animation.js:115-141` vs `views/partials/header.ejs:74`, `:110` | Dark mode keeps the dark-mode colour computed at load; the commit `647504c` ("fixed some colors causing in dark mode invisible") was a partial fix. |
| F3 | **Particle interactivity is dead by design.** The container has `pointer-events: none`, so `onhover: grab` and `onclick: push` in the config can never fire. | `public/css/style.css:786` vs `public/js/particles-config.js:71-83` | The "interactive background" advertised in the README does not interact. |
| F4 | **The two theme switches desynchronise.** `toggleTheme()` flips `data-theme` but never syncs the other checkbox's `checked` state. | `public/js/main.js:204-232` | Toggling on desktop then opening the mobile menu shows the wrong switch position. |
| F5 | **The client-side "SPA" breaks page scripts.** `spa.js` replaces `<main>.innerHTML` with fetched HTML; scripts inside `<main>` are not re-executed. | `public/js/spa.js:24-28`, `views/contact.ejs:181` (`faq.js` lives inside `<main>`) | Navigate to `/contact` client-side and the FAQ accordion is dead until a hard reload. |
| F6 | **Same SPA breaks page-scoped listeners.** Anything bound once in `main.js` to elements inside `<main>` (e.g. the contact form handler) is not rebound after a swap. | `public/js/main.js:78-104` + `public/js/spa.js:24-28` | Silent breakage on every client-side navigation. |
| F7 | **Double handling of language links.** `main.js` handles `?lang=` links with `preventDefault` + `pushState` + `handleNavigation`, and `spa.js` also intercepts every same-host link on `body`. | `public/js/main.js:145-170`, `public/js/spa.js:63-73` | Order-dependent behaviour; can trigger two fetches or a full reload. **needs browser check** |
| F8 | **Language links get the `active` class on the home page.** `spa.js` derives the page name from the href; `?lang=en` yields `""` → `home`. | `public/js/spa.js:37-45` | Wrong highlight state in the language dropdown. |
| F9 | **Scroll-reveal hides content by default.** `.card`, `.project-card`, `.learning-card` start at `opacity: 0` and only become visible when JS adds `.scrolled`. | `public/css/style.css:959-968`, `public/js/main.js:56-75` | If JS fails, is blocked, or `prefers-reduced-motion` is honoured later, large parts of the page are invisible. No `<noscript>` fallback. |
| F10 | **`scroll-behavior: smooth` + `window.scrollTo(0, 0)`** in the SPA makes page changes animate instead of snapping. | `public/css/style.css:49`, `public/js/spa.js:55` | Janky navigation. |
| F11 | **Dead JS for elements that do not exist.** `main.js` binds `#contact-form`; there is no form anywhere in `views/`. | `public/js/main.js:78-104`, `views/contact.ejs` (no `<form>`) | The contact page has **no contact form at all** — only an email link. |
| F12 | **Unvalidated `lang` parameter.** `?lang=anything` renders Spanish and emits `lang="anything"`. Repeated params (`?lang=en&lang=es`) produce an array. | `routes/index.js:9`, `views/partials/header.ejs:2`, `app.js:24` | Invalid `lang` attribute, wrong language, no 400 handling. |
| F13 | **FAQ is not keyboard accessible.** Questions are `<div>`s with click handlers; no `button`, no `tabindex`, no `aria-expanded`. | `public/js/faq.js:5-20`, `views/contact.ejs:79-91` | Fails WCAG 2.1.1 (keyboard) and 4.1.2 (name/role/value). |
| F14 | **Theme switch has no accessible name.** `<label class="theme-switch" for="…">` contains only an input and a decorative slider. | `views/partials/header.ejs:73-76`, `:109-112` | Screen readers announce an unlabelled checkbox. |

---

## 4. Design / visual problems (the "vibecoded" surface)

| # | Problem | Evidence |
| --- | --- | --- |
| D1 | **Fonts are declared but never loaded.** `font-family: 'Inter', …` and `'Fira Code', monospace` are used, but no `@font-face`, no Google Fonts link, no local font files. The page silently falls back to system fonts. | `public/css/style.css:54`, `:395` |
| D2 | **Icon font version mismatch.** The theme-switch glyphs use `font-family: "Font Awesome 5 Free"` while the page loads Font Awesome **6.4.0**. FA6 does not register the v5 family name. **needs browser check** — expect missing sun/moon icons. | `public/css/style.css:1163`, `views/partials/header.ejs:15` |
| D3 | **The theme switch knob and the moon glyph are the same pseudo-element.** `.slider:before` is defined twice with conflicting `left`/`bottom`/`top`/`transform`, and `input:checked + .slider:before { transform: translateX(26px) }` overwrites `translateY(-50%)`. | `public/css/style.css:1127-1137` vs `:1181-1189`, `:1147-1151` | Icon jumps vertically when toggled. |
| D4 | **Project images have no styling at all.** `class="project-image-thumbnail"` is used in the markup but **no CSS rule exists** for it, so screenshots render at natural size inside a flex box. | `views/projects.ejs:20,60,100,142`; no `.project-image-thumbnail` in either CSS file |
| D5 | **Conflicting `.contact-content` definitions.** `style.css` sets `max-width: 700px; margin: 0 auto; text-align: center`; `aditional.css` sets `display: flex; gap: 3rem`. The contact page gets a centred 700 px column that is also a flex row. | `public/css/style.css:576-579` vs `public/css/aditional.css:148-152` |
| D6 | **Duplicate and contradictory rules.** 33 selectors are defined more than once, including `.project-card` (twice), `.learning-icon` (in both files), `.status.completed`, `.project-links`, `h1/h2/h3`, `section`. | `public/css/style.css:455` & `:604`, `:554` & `aditional.css:105`, `:971` & `:659` |
| D7 | **Dead CSS for a form that was never built.** `.contact-form-container`, `.contact-form`, `.form-group`, `.form-success`, `.status`, `.project-status`, `.in-progress`, `.planning`, `.completed` exist in CSS and are used nowhere. | `public/css/aditional.css:205-252`, `public/css/style.css:635-662` |
| D8 | **Layout by `<br>`.** 13 `<br>` tags in `about.ejs`, 3 in `contact.ejs`, including `<br><br><br>` used as vertical rhythm. | `views/about.ejs:35,44,296,318,340`, `views/contact.ejs:101,127,152` |
| D9 | **Inline styles for layout.** 13 `style="width: NN%"` attributes drive the skill bars. | `views/about.ejs:55-131` |
| D10 | **Skill percentage bars.** "Python 90%", "Django 100%", "English 100%" are arbitrary numbers presented as data. Recruiters read them as unverifiable claims, and they contradict the seniority the site should project. | `views/about.ejs:52-134` |
| D11 | **Particle background.** A 2017-era particle field behind a hiring portfolio reads as template filler, costs paint/CPU, and fights the content for attention. | `public/css/style.css:779-787`, `public/js/particles-config.js` |
| D12 | **Two CDN dependencies with no SRI.** Font Awesome 6.4.0 CSS and particles.js 2.0.0 are loaded from `cdnjs` without `integrity`/`crossorigin`, and particles.js 2.0.0 is unmaintained. | `views/partials/header.ejs:15`, `views/partials/footer.ejs:48` |
| D13 | **Inconsistent project presentation.** The home page shows the featured project as a giant fingerprint icon while `/projects` shows a real screenshot for the same project. | `views/index.ejs:127-132` vs `views/projects.ejs:19-21` |
| D14 | **No visual hierarchy for the thing that matters.** The hero's primary action is "View Projects"; there is no CV download, no availability signal, no "what I do for you" line above the fold. | `views/index.ejs:21-28` |

---

## 5. Accessibility (WCAG 2.2 AA target)

| # | Issue | Evidence |
| --- | --- | --- |
| A1 | **Focus is explicitly removed.** `.btn { outline: none }` with no replacement focus style anywhere in the CSS. | `public/css/style.css:140` |
| A2 | **No `:focus-visible` styles at all** in either stylesheet. | both CSS files |
| A3 | **Low-contrast accent text in light mode.** `--highlight: #4ade80` on `#ffffff` ≈ 1.9:1 (used for "Welcome" and section underlines); `--accent-primary: #3da9fc` on `--accent-secondary: #e0f2fe` ≈ 2.2:1 (used for every `.tag`). | `public/css/style.css:18`, `:7-8`, `:344-349`, `:518-525` |
| A4 | **Secondary text on tinted background.** `--text-secondary: #64748b` on `--bg-secondary: #f8fafc` ≈ 4.4:1 — below 4.5:1 for body copy. | `public/css/style.css:4`, `:6` |
| A5 | **Off-screen mobile menu stays focusable.** `.mobile-menu` is translated out of view with `transform` but is not `visibility: hidden`/`inert`, so its links remain in the tab order. | `public/css/style.css:285-302` |
| A6 | **No `prefers-reduced-motion` handling** despite scroll-reveal, hover lifts, spinner, and a particle canvas. | `public/css/style.css:959-968`, `:1011` |
| A7 | **Dropdown has no ARIA.** `.language-display` is a `<button>` without `aria-expanded` / `aria-haspopup`; the menu has no `role="menu"`. | `views/partials/header.ejs:78-85` |
| A8 | **No skip link**, no `<main>` landmark label, no `aria-current="page"` on the active nav item (it only toggles a class). | `views/partials/header.ejs:59-70` |
| A9 | **Images lack intrinsic dimensions** (`width`/`height`), so cards shift while loading. | `views/projects.ejs:20,60,100,142` |
| A10 | **Heading order is broken on `/projects`**: `h1` (page header) → `h2` (card title) → `h3` (labels) is fine, but the home page uses `h1` "Welcome", `h2` name, `h3` role — the name is not the page's primary heading. | `views/index.ejs:7-11` |

---

## 6. SEO and metadata

| # | Issue | Evidence |
| --- | --- | --- |
| S1 | **One title for every page.** The `<title>` is hardcoded in the shared header and never varies by route. | `views/partials/header.ejs:6-12` |
| S2 | **No meta description, no Open Graph, no Twitter card, no canonical URL.** | `views/partials/header.ejs:3-16` |
| S3 | **No `hreflang` alternates** even though the site is bilingual. | — |
| S4 | **No `robots.txt`, no `sitemap.xml`** (both 404 in production). | production check |
| S5 | **No structured data** (`Person`, `ProfilePage`) — the site is invisible to rich-result queries. | — |
| S6 | **Language is a query parameter**, so `/about` and `/about?lang=es` are separate URLs with no canonical strategy. | `routes/index.js:22-27` |
| S7 | **The 404 page returns 404 correctly** but injects its `<style>` inside `<main>`, which the SPA swap then re-injects. | `views/404.ejs:25-61` |

---

## 7. Code health and repo hygiene

| # | Issue | Evidence |
| --- | --- | --- |
| C1 | **`node_modules` is committed.** 1 136 of 1 163 tracked files are inside `portfolio-website/node_modules/`. `.gitignore` lists `node_modules/` but the files were already tracked. | `git ls-files` |
| C2 | **`dotenv` is a declared dependency that is never used.** No `require('dotenv')` anywhere; only `process.env.PORT` is read. | `package.json:19`, `app.js:7` |
| C3 | **No `engines` field**, so the Node version is implicit (local: v26.13.1). | `package.json` |
| C4 | **No test, lint, or format scripts.** Only `start` and `dev`. | `package.json:6-9` |
| C5 | **`.gitignore` contains a single line.** No `.env`, no `.vercel`, no OS/editor files. | `portfolio-website/.gitignore` |
| C6 | **No `.env.example`** although the README tells users to create `.env`. | `readme.md` |
| C7 | **Legacy Vercel config.** `builds` + `routes` (v2 style) instead of zero-config/rewrites. Works today, blocks newer features. | `vercel.json` |
| C8 | **No security headers and no `trust proxy`.** No CSP, no `helmet`, and `req.ip` would be wrong behind Vercel if rate limiting is ever added. | `app.js` |
| C9 | **Static assets have no cache headers.** `express.static` defaults, no `maxAge`/immutable. | `app.js:14` |
| C10 | **Comment language is mixed** (Spanish comments inside English-facing code and vice versa). | `public/js/main.js:4`, `views/about.ejs:264` |
| C11 | **README is stale.** It documents particles, dark mode and a contact form backend as "future work"; the form never existed and the repo URL in it is wrong (`portfolio-website.git` vs `portfolio-joacoaguilar.git`). | `readme.md` |

---

## 8. Content and positioning problems

This is the part that costs interviews. The site describes a student; the CV
describes an engineer with ~17 months of professional work across three
companies (see `02-content-and-positioning.md`).

| # | Problem | Evidence |
| --- | --- | --- |
| P1 | **"Currently learning Node.js and Flutter"** in the hero, while the CV shows a shipped Flutter + Swift app and Node/Django production work. | `views/index.ejs:12-20` |
| P2 | **No work history at all.** Three roles (3B Tecnologias Aplicadas, CENTER AI, xenio.mx) are absent from the site. | whole `views/` |
| P3 | **"What I'm Learning" and "Goals" sections dominate the page** and push real experience out of view. | `views/index.ejs:164-213`, `views/about.ejs:143-239`, `:269-364` |
| P4 | **Skill bars instead of evidence.** Percentages are not verifiable; a short "what I shipped" list is. | `views/about.ejs:52-134` |
| P5 | **Projects are described as features, not outcomes.** No problem, role, constraint, result, or number. | `views/projects.ejs:24-56` |
| P6 | **No CV/resume download**, no availability signal above the fold, no location/relocation clarity outside the contact page. | `views/index.ejs`, `views/contact.ejs:57-66` |
| P7 | **Contact requires a mail client.** No form, no copy-email button, no calendar link. | `views/contact.ejs:21-56` |
| P8 | **Duplicated "What I'm Learning" content** on both home and about, with Docker described twice in different words. | `views/index.ejs:164-213`, `views/about.ejs:269-364` |
| P9 | **The FAQ answers questions nobody asks** ("Do you work remotely?") instead of the ones recruiters ask (availability, timezone, English level, contract type). | `views/contact.ejs:78-176` |

---

## 9. Performance notes

- No build step and no bundling: every page loads 2 CSS files + 2–3 JS files
  plus 2 CDN requests. Fine at this size, but the particle canvas (F1) and the
  1920 px PNG screenshots are the real cost.
- `api-rest.png` is 120 KB at 1920×644; `ecuaciones-preview.png` is 227 KB at
  1920×1080. No `srcset`, no WebP/AVIF, no explicit dimensions (A9).
- The loading overlay + spinner exist only to mask the SPA fetch (F5/F6).

---

## 10. Verify in a browser before using as acceptance evidence

These are strong code-level conclusions but were not visually confirmed:

1. Two stacked particle canvases (F1).
2. Missing sun/moon glyphs in the theme switch (D2) and the knob jump (D3).
3. Whether the language dropdown double-fires (F7).
4. Whether the FAQ really dies after client-side navigation (F5).
5. Exact rendering of the unstyled project images (D4).

## 11. Severity summary

| Severity | Count | Items |
| --- | --- | --- |
| Critical (visible to every visitor) | 4 | Broken images/favicon (§2), no contact form (F11), no work history (P2), no meta/SEO (S1–S5) |
| High (breaks behaviour or trust) | 12 | F1, F2, F4, F5, F6, F9, F13, F14, D1, D2, D4, D10 |
| Medium (quality and maintainability) | 20 | F3, F7, F8, F10, F12, D3, D5–D9, D11–D14, A1–A10, C1–C11 |
| Low (polish) | rest | C10, S7, F13 wording, etc. |

---

## 12. Addendum (findings added after the first pass)

| # | Finding | Evidence |
| --- | --- | --- |
| C12 | **`public/images/portfolio-preview.png` is tracked but never referenced.** It is a real 1896×932 screenshot (not a placeholder) that no view uses. Either wire it to a project card or delete it. | `git ls-files` lists it; no `src="/images/portfolio-preview.png"` in any `.ejs` |
| C13 | **`portfolio-website/docs/` is untracked.** This documentation set exists only in the working tree (`git status` shows `?? portfolio-website/docs/`). Committing it is a decision for the user; until then, an agent cloning the repo will not see these instructions. | `git status --short` |
| — | The three placeholder files are confirmed to be ASCII text, e.g. `public/images/favicon.png` contains the single line `This is a placeholder for favicon.png. Please replace with a real favicon.` | file contents |
