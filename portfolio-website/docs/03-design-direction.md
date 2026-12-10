# 03 — Design direction

**Decision:** the rebuild uses the `professional` skill as the base method and
`minimal` for whitespace and restraint.

- Invoke: `awesome-design-skills:professional` and `awesome-design-skills:minimal`
- Source of truth on disk:
  `/home/joaquin/Documents/DESIGN/awesome-design-skills/skills/professional/SKILL.md`
  and `.../minimal/SKILL.md` (plus each `DESIGN.md` for tokens)
- Installed copy: `~/.qoder/plugins/cache/local/awesome-design-skills/0.1.0/skills/<slug>/SKILL.md`

The skill files are the authority for **method**: semantic tokens over raw
values, explicit interaction states, testable accessibility criteria, quality
gates, and the required output structure. Where this document and a skill
disagree, this document wins for **brand, palette, and typography** — see §1.

---

## 1. Mandatory deviation from the skill's brand (read before designing)

The `professional` skill ships this brand line and palette:

```
Brand: Electronics shop
primary=#FECE14  secondary=#000000  surface=#FFFFFF  text=#111827
fonts: primary=Poppins, display=Poppins, mono=IBM Plex Mono
```

A yellow "electronics shop" identity on a hiring portfolio would be a
different kind of mistake than the current one. **Do not ship the skill's
brand.** Keep its method and override its identity with §2.

Record the deviation in the design PR/commit message so a future agent does not
"fix" it back to yellow.

The `minimal` skill's palette (`surface #F4F4F1`, `text #0C0C09`,
`secondary #312C85`) is a much better starting point and is adopted below.

---

## 2. Design tokens (proposed, to be validated by the design agent)

One accent colour. Two surfaces. Two text colours. Nothing else without a
written reason.

### 2.1 Light theme

| Token | Value | Use |
| --- | --- | --- |
| `--surface` | `#F4F4F1` | Page background |
| `--surface-raised` | `#FFFFFF` | Cards, header, panels |
| `--surface-sunken` | `#EAEAE6` | Section alternation, code blocks |
| `--text` | `#0C0C09` | Body and headings |
| `--text-muted` | `#4A4A45` | Secondary copy (must stay ≥ 4.5:1 on `--surface`) |
| `--border` | `#DCDCD6` | Hairlines, card borders |
| `--accent` | `#312C85` | Links, primary CTA, focus ring |
| `--accent-contrast` | `#FFFFFF` | Text on `--accent` |
| `--success` | `#16A34A` | "Available" status only |
| `--warning` | `#D97706` | Not used on the public site |
| `--danger` | `#DC2626` | Form errors only |

### 2.2 Dark theme

| Token | Value | Notes |
| --- | --- | --- |
| `--surface` | `#0C0C09` | |
| `--surface-raised` | `#161613` | |
| `--surface-sunken` | `#1E1E1A` | |
| `--text` | `#F4F4F1` | |
| `--text-muted` | `#A8A8A0` | Verify ≥ 4.5:1 on `--surface` |
| `--border` | `#2E2E29` | |
| `--accent` | `#8B87E8` | Lightened indigo; verify ≥ 4.5:1 on `--surface` |
| `--accent-contrast` | `#0C0C09` | |

Both themes are required. Dark mode must not be an inversion of light mode —
surfaces and borders are re-picked, not filtered.

### 2.3 Spacing, radius, elevation

- Spacing scale: `4 / 8 / 12 / 16 / 24 / 32 / 48 / 64` (both skills agree on
  the first six). Section padding `64` desktop, `40` mobile.
- Radius: `4px` small, `8px` medium, `0` for full-bleed sections. No pill
  buttons except tags.
- Elevation: at most **one** shadow token
  (`0 1px 2px rgb(0 0 0 / 0.06), 0 8px 24px rgb(0 0 0 / 0.06)`), used on cards
  only. Prefer a 1px border to a shadow.
- No glow, no blur cards, no gradient backgrounds.

### 2.4 Typography

- **Display + body: Inter** (variable, self-hosted). Rationale: the current CSS
  already declares Inter, it is neutral, and one family keeps requests low.
- **Mono: Inconsolata** (from `minimal`) for labels, dates, and code. Self-hosted.
- **No CDN fonts.** Ship `woff2` files in `public/fonts/` with
  `font-display: swap` and a metric-matched fallback. This fixes audit D1.
- Type scale (fluid, `clamp()`), desktop → mobile:

| Role | Size |
| --- | --- |
| Display (h1) | `clamp(2.25rem, 1.6rem + 2.6vw, 3.5rem)` / line-height 1.05 / weight 700 |
| h2 | `clamp(1.75rem, 1.4rem + 1.4vw, 2.25rem)` / 1.15 / 700 |
| h3 | `1.25rem` / 1.3 / 600 |
| Body | `1rem` (16px) / 1.6 / 400 |
| Small | `0.875rem` / 1.5 / 400 |
| Label (mono, caps) | `0.75rem` / 1.4 / 500 / letter-spacing 0.06em |

- Measure: 60–72 characters for body copy. Never let a paragraph run the full
  container width.
- Weights actually used: 400, 500, 600, 700. Do not load the full 100–900 range.

---

## 3. Layout

- Container: `max-width: 1120px`, `padding-inline: 24px` (16px under 480px).
- Grid: 12 columns desktop, 6 tablet, 1 column mobile. Section content aligns to
  the same left edge — no centred-everything.
- Breakpoints: `480 / 768 / 1024 / 1280`. Mobile-first CSS.
- Above the fold (desktop, 1440×900): headline, sub-line, three proof points,
  availability, two CTAs. Nothing decorative.
- Section rhythm: one idea per section, `64px` between sections, a visible
  section label in mono caps instead of a decorative underline bar (the current
  green underline under every title is a template tell — audit D-list).
- Fixed header is fine, but it must not cover anchor targets
  (`scroll-margin-top`).

---

## 4. Component inventory (only what the new site needs)

| Component | Requirements |
| --- | --- |
| Skip link | First focusable element, visible on focus |
| Header | Logo/wordmark, 4 nav links with `aria-current="page"`, theme toggle, language switch |
| Theme toggle | Real `<button>` with `aria-pressed`, visible label or `aria-label`, icon that reflects state |
| Language switch | `<button aria-expanded>` + menu, or two links with `hreflang`; must work without JS |
| Hero | h1, sub-line, proof-point list, availability, 2 CTAs |
| Button | Primary (accent fill) and secondary (1px border). `:focus-visible` ring ≥ 2px, offset 2px. Minimum target 44×44px |
| Case-study card | Screenshot (16:10, `object-fit: cover`, explicit `width`/`height`), title, role/dates, 2–3 bullets, outcome line, links |
| Capability group | Label + list. No bars, no percentages |
| Work-history entry | Role, company, dates, location, 3–4 bullets |
| Credential card | Name, ID, verify link |
| Contact block | Email with copy button, LinkedIn, GitHub, availability, timezone |
| Footer | Name, role, 3 links, copyright. No "Built with Node.js, Express and EJS" line |

Everything else (particles, spinner, scroll-reveal, loading overlay, code-block
hero, FAQ accordion) is **not** in the inventory. If it is not listed here, it
needs a written justification to exist.

---

## 5. Imagery

- Real screenshots only. The two placeholder text files
  (`gaiacare-preview.png`, `cubiculos-preview.png`) and the placeholder
  `favicon.png` must be replaced before any design work is judged (audit §2).
- Format: WebP (AVIF optional) with PNG fallback only if needed. Target
  ≤ 120 KB per card image at 1200×750.
- Always set `width`/`height` and `aspect-ratio` to prevent layout shift.
- No stock photos, no AI-generated portraits, no emoji as icons.
- Icons: inline SVG (a small hand-picked set) or a self-hosted subset. The
  Font Awesome CDN dependency is dropped (audit D12).

---

## 6. Motion

- Motion is optional, never required to read the page.
- No scroll-reveal that hides content by default (audit F9). If reveal is used,
  content must be visible when JS is unavailable, and the animation must be
  opt-out via `@media (prefers-reduced-motion: reduce)`.
- Hover: colour/border change only. No `translateY(-5px)` card lifts.
- No particles, no parallax, no marquee, no auto-playing anything.
- Transitions ≤ 200ms for state changes.

---

## 7. Anti-vibecode rules (banned by default)

A design that trips any of these fails review, no matter how polished it looks.

1. Particle or animated-gradient background.
2. Gradient text, neon glow, glassmorphism blur cards.
3. Emoji used as icons or bullets.
4. "Welcome" / "Hi, I'm" hero with no claim in it.
5. Three identical icon cards as the main content of a section.
6. Skill percentage bars or radial progress rings.
7. Fake testimonials, fake logos, fake "trusted by" strips.
8. Placeholder or stock imagery anywhere.
9. Centred-everything layout with no left rail.
10. Decorative underline bars under every heading.
11. Unverifiable adjectives ("passionate", "robust", "seamless", "amazing").
12. A footer that says which framework built the site.
13. Dark mode as a filter inversion of light mode.
14. Animations that run on scroll without a reduced-motion escape.

---

## 8. Design QA gates

The design agent must produce evidence for each gate, not a claim.

| Gate | Evidence required |
| --- | --- |
| Contrast | Every text/background pair measured; body ≥ 4.5:1, large text ≥ 3:1, UI borders ≥ 3:1 |
| Focus | Screenshot or CSS diff showing a visible `:focus-visible` ring on every interactive element |
| Tokens | No raw hex or px spacing outside the token block |
| Type | Max 2 families; no unused weights shipped |
| Spacing | Every value on the scale; no `<br>` for layout |
| States | Default / hover / focus-visible / active / disabled defined for buttons and links |
| Themes | Both themes reviewed at 1440×900 and 390×844 |
| Imagery | Every image is a real asset with dimensions and alt text |
| Anti-vibecode | §7 checked item by item |
| Skill conformance | The `professional` + `minimal` quality gates and required output structure are satisfied, with §1 deviation noted |
