# Agent 04 — SEO, performance and headers

| Field | Value |
| --- | --- |
| Role | SEO / performance / HTTP-hardening engineer |
| Phase | **P4** in `04-build-plan.md` |
| Branch | `rebuild/p4-seo-perf` |
| Depends on | P3 (final markup) · P1 (titles and descriptions come from approved copy) |
| Blocks | P5, P7 |

---

## Mission

Make the site findable, fast, and harder to abuse:

- Every page gets a unique title, description, canonical, `hreflang`, Open
  Graph and Twitter tags.
- `robots.txt` and `sitemap.xml` exist (both currently **404** in production).
- Structured data describes the person and the projects.
- Response headers are set deliberately.
- The `?lang=` parameter is validated.
- Images are converted and sized properly.
- Lighthouse meets the thresholds in `06` §7.

---

## Read first (in this order)

1. `docs/01-current-state-audit.md` §6 (S1–S7), §9 (performance), §7 (C-list:
   headers, cache, trust proxy, `vercel.json`).
2. `docs/02-content-and-positioning.md` §3 (routes) and §1 (facts for schema).
3. `docs/06-qa-checklist.md` §6 (SEO), §7 (performance), §9 (security headers).
4. `docs/05-dependencies-and-npm.md` §11 — which packages are acceptable, and
   which must never become runtime dependencies.

---

## In scope

| Path | Action |
| --- | --- |
| `views/partials/head-meta.ejs` | **Create** — the metadata partial Agent 02 includes |
| `public/robots.txt` | Create |
| `public/sitemap.xml` | Create (or generate at request time if it must stay in sync) |
| `app.js` | Headers, cache control, `trust proxy`, body limits, `?lang=` validation |
| `routes/index.js` | Language validation and per-page metadata variables |
| `public/images/**` | Convert to WebP at correct dimensions (build-time tool only) |
| JSON-LD | Inline in `head-meta.ejs` |

## Out of scope — do not touch

- Page markup and layout (Agent 02) — you supply metadata, not structure
- `public/css/**`, `public/js/**`, `public/fonts/**`
- Copy wording (Agent 03) — you may shorten a title to fit, never rewrite claims
- `package.json` dependency additions without approval (Agent 06 owns the
  manifest; request, do not install)
- `vercel.json` structural changes (Agent 06) — report what you need

---

## Shared-file protocol with Agent 02

- You **own** `views/partials/head-meta.ejs`, `app.js`, and `routes/index.js`.
- Agent 02 includes your partial from `header.ejs` and must not edit it.
- Agent 02 may request a route change; you implement it or explain why not.
- `head-meta.ejs` must accept a small, documented set of variables, e.g.
  `page`, `language`, `title`, `description`, `canonicalPath`, and an optional
  `schema` object. Document them at the top of the file.

---

## Hard rules

1. **Facts only.** Titles and descriptions come from approved copy. Never invent
   a claim to fill a meta tag. Never put a metric in a description that is not
   in `02` §1.
2. **Absolute canonical URLs** using the real production origin
   (`https://portfolio-joacoaguilar.vercel.app` — confirm whether a custom
   domain exists before hard-coding).
3. **`hreflang` must be reciprocal** and include `x-default`.
4. **No third-party scripts.** If a tag needs one, stop and report — the design
   direction forbids external requests.
5. **CSP must not break the site.** Start from a conservative policy, then
   verify every page in a browser. A CSP that silently blocks the theme
   bootstrap is worse than no CSP.
6. **No render-blocking script** in `<head>` without `defer`.
7. **Build-time image tooling only.** `sharp` (if used) must not become a
   runtime dependency of the serverless function.
8. **Do not break caching.** HTML must not be cached long-term; static assets
   may be immutable only if filenames are hashed.
9. **No `noindex` on public pages.**

---

## Deliverables

| Deliverable | Notes |
| --- | --- |
| `views/partials/head-meta.ejs` | Documented variables, per-page metadata |
| `public/robots.txt`, `public/sitemap.xml` | Both must return 200 |
| JSON-LD | `Person`, `WebSite`, plus `SoftwareSourceCode`/`CreativeWork` per project |
| `app.js` changes | Security headers, cache headers, `trust proxy`, `?lang=` validation |
| Image conversion | WebP, ≤ 120 KB per card image at 1200×750, explicit dimensions |
| OG image | A real 1200×630 image — **no placeholder** |
| Lighthouse + rich-results reports | Evidence for `06` §6 and §7 |

---

## Metadata to produce per page

| Page | Title pattern | Description source |
| --- | --- | --- |
| `/` | Name + role (from approved hero) | Approved sub-line, shortened |
| `/projects` | Projects · Name | One sentence describing the work |
| `/about` | About · Name | Work-history summary |
| `/contact` | Contact · Name | Availability + how to reach |
| 404 | Page not found · Name | No description, `noindex` |

Every page: canonical, `hreflang` (`en`, `es`, `x-default`), Open Graph
(`og:title`, `og:description`, `og:type`, `og:url`, `og:image`,
`og:locale`/`og:locale:alternate`), Twitter (`summary_large_image`).

---

## Structured data

- `Person`: name, job title, address (Chiapas, MX), `sameAs` → GitHub, LinkedIn,
  credential URL. **Only verified facts.**
- `WebSite`: name, url, inLanguage.
- Per project: `SoftwareSourceCode` (repo URL, programmingLanguage) or
  `CreativeWork`. Use the real repo and demo URLs from `02` §1.5.
- The Microsoft credential can be represented with `hasCredential` or a simple
  `Person` property; validate whatever you choose in a rich-results test.

---

## Step by step

1. Confirm the production origin and whether a custom domain exists.
2. Create `head-meta.ejs` with documented variables; keep it small.
3. Add per-page metadata variables in `routes/index.js` and validate `lang`.
4. Create `robots.txt` and `sitemap.xml`; verify both return 200 locally.
5. Add JSON-LD; run a rich-results test.
6. Add security and cache headers in `app.js`; verify each header with `curl -I`.
7. Convert and resize images; update references **with** Agent 02 (you may
   change the `src`/`srcset` attributes in views for image work — this is the
   one markup exception you have; announce it in the PR).
8. Run Lighthouse (mobile) on the home page; iterate until the `06` §7
   thresholds are met.
9. Open a PR with the reports attached.

---

## Acceptance criteria

- [ ] `06` §6 (SEO) fully passes with evidence.
- [ ] `06` §7 (performance) passes: Lighthouse Performance ≥ 95, LCP < 2.5 s,
      CLS < 0.1, INP < 200 ms, home page weight < 500 KB.
- [ ] `06` §9 rows 9.1–9.4 pass (headers present, CSP does not break the site).
- [ ] `robots.txt` and `sitemap.xml` return 200.
- [ ] `?lang=zz` and `?lang=en&lang=es` behave correctly.
- [ ] Every image has explicit dimensions and no placeholder file is referenced.
- [ ] Rich-results test passes for `Person`.
- [ ] Zero third-party requests remain.

---

## Handoff

- To **Agent 02**: the variable contract for `head-meta.ejs` and any image
  attribute changes you made.
- To **Agent 05**: the header list and the CSP, so the a11y/QA pass can confirm
  nothing is blocked.
- To **Agent 06**: any dependency you need (`helmet`, `compression`,
  `sharp`) — request it, do not install it.

## Report format

```
Phase: P4 — SEO, performance, headers
Branch: rebuild/p4-seo-perf
Files created / modified: <lists>
Metadata added: <per page>
Headers set: <list with values>
Lighthouse (mobile, home): Performance <n>, LCP <n>, CLS <n>, INP <n>
Page weight (home): <n> KB
Not verified: <items + reason>
Open questions for the user: <list>
```
