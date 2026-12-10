# Agent 03 — Content and copy

| Field | Value |
| --- | --- |
| Role | Content strategist / technical copywriter |
| Phase | **P1** in `04-build-plan.md` |
| Branch | `rebuild/p1-content` |
| Depends on | The user's answers to the `TODO(owner)` list |
| Blocks | P2 (component sizing) and P3 (pages) |

---

## Mission

Turn the verified experience in `02-content-and-positioning.md` into approved,
hireable copy for every page, in English and Spanish, and hand it to the
frontend agent as data — not as scattered ternaries inside templates.

The site's only job is to convert a stranger with 20 seconds into an interview.
Today it describes a student. The CV describes an engineer who shipped a mobile
app to TestFlight, built a CFDI 4.0 invoicing system integrated with the SAT,
and built AWS Lambda + Azure AI pipelines. Write the second story.

---

## Read first (in this order)

1. `docs/02-content-and-positioning.md` — **your source of truth.** §1 verified
   experience, §2 positioning, §3 information architecture, §4 content blocks,
   §5 the open questions, §6 bilingual rules.
2. `docs/01-current-state-audit.md` §8 (P1–P9 content problems) — what is wrong
   with the current copy.
3. `docs/03-design-direction.md` §7 rule 11 — banned adjectives.
4. `docs/06-qa-checklist.md` §3 — your acceptance criteria.

---

## In scope

| Path | Action |
| --- | --- |
| `content/` or `locales/` (new) | Create — the copy data files |
| `content/case-studies/*.md` (new) | Create — one per project, for review |
| Copy review notes | Create — what was cut and why |

You **do not** edit `views/**`. You deliver data and a consumption spec; Agent
02 wires it.

## Out of scope — do not touch

- `views/**`, `public/**`, `routes/**`, `app.js`
- `package.json`, `vercel.json`
- Design decisions (Agent 01) and markup (Agent 02)

---

## Hard rules

1. **Never invent a fact.** No metric, no percentage, no employer, no client, no
   testimonial, no outcome that is not in `02` §1. If it is missing, write
   `TODO(owner)` and stop; do not paper over it with vague language.
2. **Verbatim facts, tightened phrasing.** Dates, titles, companies, and
   technologies stay exactly as verified. You may compress sentences, never
   change meaning.
3. **Banned words:** passionate, robust, seamless, amazing, cutting-edge,
   synergy, dynamic, results-driven, and any adjective you cannot defend with
   evidence.
4. **First person, active voice.** Past tense for roles, present tense for
   capabilities. No "I am passionate about technology".
5. **One idea per sentence.** Concrete nouns beat abstractions.
6. **Equal weight is a lie.** Decide per project whether it is a **case study**
   (real outcome) or a **code sample** (school/hackathon work) and label it
   accordingly. Do not present four projects as four equals.
7. **Spanish is a real translation**, not a machine pass, and it must have the
   same keys as English. Technical terms stay in English where that is how they
   are used professionally.
8. **Recruiter-first ordering.** On every page, the most hiring-relevant
   information comes first.

---

## What to delete from the current site

From `02` §2.4 — remove, do not rewrite:

- All skill percentage bars (Python 90 %, Django 100 %, English 100 %, …).
- "Currently learning Node.js and Flutter" in the hero.
- "What I'm Learning" and "Goals" as sections (fold genuine learning into one
  line in About).
- The current FAQ's generic questions.
- Duplicated project descriptions that appear on both home and `/projects`.
- The "Welcome" hero and the code-block hero.

---

## Deliverables

| Deliverable | Content |
| --- | --- |
| `locales/en.json` + `locales/es.json` (or an equivalent single module) | Every UI and page string, same keys in both files |
| Per-page copy | Home, Projects, About, Contact, 404 |
| Case studies | One per project, using the template in `02` §4.2 |
| Work history | 3 roles, reverse chronological, 3–4 bullets each, from `02` §1 |
| Recruiter FAQ | The 6 questions in `02` §4.4, answered only where the user has confirmed the answer |
| Capability groups | Backend / Mobile / Cloud & AI / Data / Tooling / Domain — only what the user can defend in an interview |
| Consumption spec | A short note telling Agent 02 exactly how to read the files (key naming, nesting, how a page picks its strings) |
| Removal list | What was deleted from the old copy and why |

### Key naming convention (proposal)

```
page.home.hero.headline
page.home.hero.subline
page.home.proofpoints[0..2]
page.projects.<slug>.title | role | dates | stack | context | built[] | outcome | links
page.about.history[0..2].role | company | dates | location | bullets[]
page.contact.faq[0..5].question | answer
ui.header.nav[0..3].label
ui.footer.copyright
```

Keep keys flat enough that a missing key is obvious in review.

---

## Step by step

1. Read `02` §1 and §5. List every `TODO(owner)` that blocks copy.
2. **Stop and ask the user** for those answers. Do not write around them.
3. Get the hero headline choice (A, B, or C in `02` §2.2). One only.
4. Draft English copy for all pages, then the case studies.
5. Draft the Spanish translation with the same keys.
6. Self-review against the banned-word list and the "no invented fact" rule.
7. Run `06` §3 against your own files.
8. Open a PR with the data files, the case studies, the removal list, and the
   consumption spec.

---

## Acceptance criteria

- [ ] `grep -rn "TODO(owner)" locales/ content/` returns nothing.
- [ ] Every fact traces to `02` §1 (spot-check at least 10 claims).
- [ ] No banned adjective appears in either language.
- [ ] EN and ES have identical key sets; no English-only string in the Spanish
      build.
- [ ] No skill percentage or progress bar language remains.
- [ ] Every project entry answers: problem, role, what I built, outcome.
- [ ] Hero states the role and at least one concrete proof point in the first
      sentence.
- [ ] `06` §3 rows pass with evidence.

---

## Handoff to Agent 02

Provide:

1. The exact file paths and the key naming convention.
2. A list of any string that needs a variable (dates, counts) so Agent 02 knows
   where interpolation is required.
3. The per-page character budget for the hero and the case-study cards, so
   Agent 01/02 can size components realistically.

## Report format

```
Phase: P1 — Content and copy
Branch: rebuild/p1-content
Files created: <list>
Strings written: <count EN / count ES>
TODO(owner) remaining: <list — must be empty before merge>
Facts that could not be verified: <list>
Banned words found and removed: <list>
Open questions for the user: <list>
```
