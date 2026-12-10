# 06 — QA checklist (definition of done)

Nothing ships until every applicable row below is checked **with evidence**.
A checked box without evidence is not a pass.

**How to use this file**

1. Copy the phase-relevant sections into the PR description.
2. For each row, record the evidence next to it: a command output, a screenshot
   path, a Lighthouse/axe report, or a URL.
3. If a row cannot be verified, write `NOT VERIFIED — <reason>` and stop. Do not
   silently skip it.
4. Rows marked **BLOCKER** must pass before any production deploy.

Legend: `B` = blocker, `S` = should, `N` = nice to have.

---

## 1. Repository and process

| # | Lv | Check | Evidence |
| --- | --- | --- | --- |
| 1.1 | B | Work is on a `rebuild/<phase>` branch, not `master` | `git branch --show-current` |
| 1.2 | B | No force push, no history rewrite, no `reset --hard` in the branch history | `git log --oneline` |
| 1.3 | B | `node_modules` is not tracked | `git ls-files node_modules \| wc -l` → 0 |
| 1.4 | B | `npm ci` succeeds from a clean clone | command output |
| 1.5 | S | `package.json` has `engines` matching the deploy runtime | file diff |
| 1.6 | S | `.env.example` exists and lists every variable the app reads | file |
| 1.7 | S | PR description lists audit IDs addressed and QA rows verified | PR text |
| 1.8 | B | No secret, token, or personal credential is committed | `git diff` review |

---

## 2. Functional correctness

| # | Lv | Check | Evidence |
| --- | --- | --- | --- |
| 2.1 | B | `/`, `/projects`, `/about`, `/contact` return 200 | `curl -s -o /dev/null -w '%{http_code}'` for each |
| 2.2 | B | An unknown path returns 404 with the 404 page | curl |
| 2.3 | B | Every image request returns 200 **and** decodes as an image | curl `content-type` + byte size > 1 KB, plus a browser check |
| 2.4 | B | No console errors and no failed network requests on any page | browser DevTools |
| 2.5 | B | No request goes to a third-party host (no CDN) | DevTools network filter |
| 2.6 | B | The site is usable with JavaScript disabled | DevTools → disable JS → reload each page |
| 2.7 | B | Theme toggle works and persists across reloads | manual + `localStorage` inspection |
| 2.8 | B | Language switch works **without** JavaScript (plain links) | JS-disabled check |
| 2.9 | B | Language switch works with JavaScript and does not double-fetch | DevTools network |
| 2.10 | B | `?lang=` accepts only `en`/`es`; anything else falls back or 400s | curl with `?lang=zz`, `?lang=en&lang=es` |
| 2.11 | B | Mobile menu opens, closes with Escape, and does not leave focusable hidden links | manual + tab-order check |
| 2.12 | S | Every outbound link (GitHub, LinkedIn, live demos, credential verify) resolves | `curl -I` on each |
| 2.13 | S | Email copy button copies the address and announces it | manual |
| 2.14 | B | No dead JavaScript remains for elements that do not exist | grep for each `getElementById`/`querySelector` target |

---

## 3. Content

| # | Lv | Check | Evidence |
| --- | --- | --- | --- |
| 3.1 | B | No `TODO(owner)` marker remains in shipped copy | `grep -rn "TODO(owner)" views/ locales/ content/` → 0 |
| 3.2 | B | Every fact (employer, date, technology, outcome) traces to `02-content-and-positioning.md` §1 | line-by-line review |
| 3.3 | B | No invented metric, percentage, testimonial, or client name | review |
| 3.4 | B | No skill percentage bars anywhere | grep for `width: NN%` in views |
| 3.5 | S | Hero states the role and at least one concrete proof point in the first sentence | screenshot |
| 3.6 | S | Banned adjectives absent: passionate, robust, seamless, amazing, cutting-edge, synergy | grep |
| 3.7 | B | Spanish build is a complete translation with the same keys as English | key diff |
| 3.8 | S | Every project entry answers: problem, role, what I built, outcome | review |
| 3.9 | S | Availability statement is current and matches reality | user confirmation |
| 3.10 | S | CV link (if present) downloads a current PDF | curl + open the file |

---

## 4. Design

| # | Lv | Check | Evidence |
| --- | --- | --- | --- |
| 4.1 | B | No raw hex or off-scale spacing outside the token file | grep for `#` in component CSS |
| 4.2 | B | Fonts are self-hosted; no Google Fonts or CDN font request | network panel |
| 4.3 | B | Maximum two font families; no unused weights shipped | CSS + network |
| 4.4 | B | All spacing values are on the `4/8/12/16/24/32/48/64` scale | CSS review |
| 4.5 | B | No `<br>` used for layout; no inline `style` attributes for layout | grep in views |
| 4.6 | B | Every interactive element defines default / hover / focus-visible / active (and disabled where relevant) | CSS diff |
| 4.7 | B | Both themes reviewed at 1440×900 and 390×844 | screenshots |
| 4.8 | B | Dark theme uses re-picked surfaces, not a filter inversion | CSS |
| 4.9 | B | All 14 anti-vibecode rules in `03-design-direction.md` §7 pass | item-by-item list |
| 4.10 | S | Only one shadow token exists and it is used on cards only | CSS |
| 4.11 | S | Section labels use mono caps, not decorative underline bars | screenshot |
| 4.12 | S | Images have explicit `width`/`height` and `aspect-ratio`; no layout shift on load | screenshot + CLS |
| 4.13 | B | No placeholder, stock, or AI-generated imagery | asset review |
| 4.14 | S | Icons are inline SVG or self-hosted; no icon-font CDN | network panel |
| 4.15 | S | The `professional` + `minimal` skill quality gates are satisfied, with the `03` §1 brand deviation recorded in the commit message | commit message |

---

## 5. Accessibility (WCAG 2.2 AA)

| # | Lv | Check | Evidence |
| --- | --- | --- | --- |
| 5.1 | B | axe-core reports **zero** violations on all four pages, both themes | axe report |
| 5.2 | B | Every interactive element is reachable by keyboard in a logical order | tab walk-through recording |
| 5.3 | B | `:focus-visible` ring is visible on every focusable element (≥ 2px, offset 2px, ≥ 3:1 against the background) | screenshots |
| 5.4 | B | Focus is never removed with `outline: none` without a replacement | grep for `outline` |
| 5.5 | B | Skip link is the first focusable element and becomes visible on focus | manual |
| 5.6 | B | Body text contrast ≥ 4.5:1; large text and UI borders ≥ 3:1, in **both** themes | measured table |
| 5.7 | B | Every control has an accessible name (theme toggle, language switch, copy button, mobile menu) | accessibility tree |
| 5.8 | B | Mobile menu and language menu expose `aria-expanded` and hide content with `inert`/`visibility: hidden` when closed | DOM + tab test |
| 5.9 | B | FAQ (if kept) uses real `<button>` elements with `aria-expanded` + `aria-controls` | DOM |
| 5.10 | B | Every image has meaningful alt text, or `alt=""` if decorative | DOM |
| 5.11 | B | Exactly one `h1` per page; heading levels are not skipped | DOM outline |
| 5.12 | B | Page is readable and operable at 200% zoom and at 320px width with no horizontal scroll | screenshots |
| 5.13 | B | All touch targets are at least 44×44px | measurement |
| 5.14 | B | `prefers-reduced-motion: reduce` disables non-essential motion | DevTools emulation |
| 5.15 | S | Screen-reader pass (NVDA or VoiceOver) on header, hero, case studies, contact | notes |
| 5.16 | S | Form fields (if any) have `<label>`, error messages use `aria-live`, and submission errors are announced | manual |
| 5.17 | S | `<html lang>` matches the rendered language; `hreflang` pairs are correct | DOM |

---

## 6. SEO

| # | Lv | Check | Evidence |
| --- | --- | --- | --- |
| 6.1 | B | Each page has a unique `<title>` and meta description | DOM per page |
| 6.2 | B | Canonical URL present and absolute | DOM |
| 6.3 | B | `hreflang` for `en` and `es` present and reciprocal | DOM |
| 6.4 | B | Open Graph + Twitter card tags present with a real 1200×630 image | DOM + image check |
| 6.5 | B | `/robots.txt` returns 200 and references the sitemap | curl |
| 6.6 | B | `/sitemap.xml` returns 200 and lists the four real URLs | curl |
| 6.7 | S | JSON-LD `Person` + `WebSite` validate in a rich-results test | test output |
| 6.8 | S | Project pages include `SoftwareSourceCode`/`CreativeWork` schema | test output |
| 6.9 | S | Favicon resolves and is a real image | curl + browser tab |
| 6.10 | S | No `noindex` on public pages | DOM |

---

## 7. Performance

| # | Lv | Check | Evidence |
| --- | --- | --- | --- |
| 7.1 | B | Lighthouse Performance ≥ 95 on the home page (mobile) | report |
| 7.2 | B | LCP < 2.5 s, CLS < 0.1, INP < 200 ms | Lighthouse / CrUX |
| 7.3 | B | Total page weight < 500 KB on the home page | network panel |
| 7.4 | B | No render-blocking script in `<head>` without `defer` | DOM |
| 7.5 | B | No canvas/particle animation running on any page | DOM |
| 7.6 | S | Images are WebP, ≤ 120 KB each, and lazy-loaded below the fold | network panel |
| 7.7 | S | Hero image uses `fetchpriority="high"` | DOM |
| 7.8 | S | Static assets have cache headers; HTML is not cached long-term | response headers |

---

## 8. Responsive and cross-browser

| # | Lv | Check | Evidence |
| --- | --- | --- | --- |
| 8.1 | B | Layouts verified at 320, 390, 768, 1024, 1440 px | screenshots |
| 8.2 | B | No horizontal overflow at any breakpoint | `document.documentElement.scrollWidth` check |
| 8.3 | B | Chrome (desktop), Firefox, Safari, mobile Chrome, mobile Safari all render correctly | screenshots |
| 8.4 | S | Fixed header does not cover anchor targets (`scroll-margin-top`) | manual |
| 8.5 | S | Long Spanish strings do not break the layout | screenshots in `es` |

---

## 9. Security and headers

| # | Lv | Check | Evidence |
| --- | --- | --- | --- |
| 9.1 | B | `X-Content-Type-Options: nosniff` present | response headers |
| 9.2 | B | `Referrer-Policy` present | response headers |
| 9.3 | B | Framing restricted (`X-Frame-Options` or CSP `frame-ancestors`) | response headers |
| 9.4 | S | A conservative CSP is set and does not break the site | headers + browser |
| 9.5 | B | No `eval`, no inline event handlers (`onclick=`) in markup | grep |
| 9.6 | B | `npm audit` reports 0 vulnerabilities, or every remaining one has a written accepted-risk note | `npm audit` |
| 9.7 | S | Any external script (there should be none) carries SRI + `crossorigin` | DOM |
| 9.8 | S | Request body size limits are set explicitly if a form exists | code |

---

## 10. Code health

| # | Lv | Check | Evidence |
| --- | --- | --- | --- |
| 10.1 | B | No duplicate CSS selector definitions across files | selector scan |
| 10.2 | B | No dead CSS for elements that no longer exist | class usage scan |
| 10.3 | B | No unused dependency in `package.json` | `npm ls --depth=0` + usage grep |
| 10.4 | S | Lint and format scripts exist and pass | `npm run check` |
| 10.5 | S | A smoke test covers the four routes and the 404 | `npm test` |
| 10.6 | S | Comments are in one language and describe the current behaviour | review |
| 10.7 | S | The root `readme.md` matches reality (it currently documents a contact-form backend that never existed) | file review |

---

## 11. Deployment

| # | Lv | Check | Evidence |
| --- | --- | --- | --- |
| 11.1 | B | A preview deployment exists and this whole checklist was run against it | preview URL |
| 11.2 | B | The user explicitly approved the release | user message |
| 11.3 | B | `git tag pre-rebuild` exists on the last pre-rebuild commit | `git tag` |
| 11.4 | B | After deploy: all four routes 200, images decode, robots/sitemap 200, headers present | curl + browser |
| 11.5 | B | After deploy: Lighthouse re-run on production meets the §7 thresholds | report |
| 11.6 | S | Sitemap submitted to Google Search Console | screenshot |
| 11.7 | S | LinkedIn/GitHub profile links updated if the URL or CV changed | user confirmation |

---

## 12. Sign-off

| Field | Value |
| --- | --- |
| Phase | |
| Branch | |
| Preview URL | |
| Agent | |
| Date | |
| Rows not verified | |
| Accepted risks | |
| Reviewer (user) approval | |
