# 02 — Content and positioning

The site's job is to convert a stranger with 20 seconds into an interview.
Today it describes a student; the CV describes an engineer with ~17 months of
professional work across three companies. This file is the **content source of
truth** for the rebuild.

Rules that override everything else here:

- **Never invent a number, employer, client, or outcome.** If it is not in
  §1 below, it is `TODO(owner)` and stays `TODO` until the user fills it in.
- Prefer fewer, stronger claims over many weak ones.
- Every project entry must answer: what problem, what was my role, what did I
  build, what changed because of it.

---

## 1. Verified experience (source of truth)

Taken verbatim from the user's CV. Do not reword facts; only tighten phrasing
for the web, and only in the sections marked "web-ready".

### 1.1 Full Stack Software Engineer — 3B Tecnologias Aplicadas
- **Dates:** Jan 2026 – Aug 2026 (8 months) · Full-time
- **Location:** Monterrey, Nuevo León, Mexico · Hybrid
- **What was done:**
  - Architected and developed a cross-platform mobile application using Flutter
    and iOS Swift, managing the complete development lifecycle through to
    TestFlight beta and preparing for production app store launches.
  - Engineered a comprehensive backend and frontend electronic invoicing system
    using Django and Python, ensuring strict compliance with CFDI 4.0 taxation
    standards.
  - Designed and implemented secure RESTful API endpoints to establish direct,
    real-time communication with the SAT, automating the generation and
    validation of official tax documents.
  - Integrated the mobile frontend seamlessly with the Django backend via
    Django REST Framework, establishing a scalable architecture and smooth data
    flow.
- **Skills listed:** Git, Full Stack Development, +11 more (see §5 TODO).

### 1.2 Full Stack Developer — CENTER AI
- **Dates:** Aug 2025 – Dec 2025 (5 months) · Full-time
- **Location:** Tuxtla Gutiérrez, Chiapas, Mexico
- **What was done:**
  - Recruited to join a fast-paced AI startup incubated within the Cluster de
    Tecnologías de Chiapas (HUBTECH) immediately following a hackathon victory.
  - Designed and optimized relational databases to support the underlying data
    structures for enterprise-grade SaaS platforms.
  - Developed and maintained backend services utilizing Django and Node.js,
    ensuring robust API connectivity and efficient data processing.
  - Built responsive user interfaces and integrated frontend components with
    backend endpoints, collaborating closely with the Lead Architect to deliver
    seamless application features.
- **Skills listed:** Django, Node.js, +3 more (see §5 TODO).

### 1.3 Cloud & AI Engineering Intern — xenio.mx
- **Dates:** May 2025 – Aug 2025 (4 months) · Internship
- **Location:** Tuxtla Gutiérrez, Chiapas, Mexico · On-site
- **What was done:**
  - Designed and implemented serverless microservices using AWS Lambda and
    Python to automate the reading and processing of ERP system tickets.
  - Engineered a multi-cloud integration connecting AWS functions with
    Microsoft Azure AI services (Azure OpenAI, Document Intelligence, Computer
    Vision) to extract, analyze, and intelligently categorize ticket data.
  - Developed a robust backend web application using Flask to parse, format,
    and orchestrate the data flow between AWS Lambda and Azure APIs.
  - Spearheaded the modernization of a legacy PHP system by migrating it to a
    containerized architecture using Docker, establishing reproducible
    environments and reducing technical debt.
  - Improved overall system interoperability and automated ticket resolution by
    bridging AWS serverless architecture with Azure's enterprise AI
    capabilities.
- **Skills listed:** Python, AWS Lambda, +10 more (see §5 TODO).

### 1.4 Credential
- **Microsoft Certified: Azure AI Fundamentals**
- Credential ID `490B94AFCDA681F`
- Verify: <https://learn.microsoft.com/api/credentials/share/en-us/JoaquinAguilarHernandez-3122/490B94AFCDA681F?sharingId=A3ECED21789F7AC1>

### 1.5 Projects currently on the site (public repos)

| Project | Repo | Live | Notes |
| --- | --- | --- | --- |
| API REST Fingerprint System | `JoaquiinAguilar/api-rest` | `api-rest-hackathon.onrender.com` | Hackathon project; biometric auth with a Persona sensor; Django + JS + Bootstrap. This is the hackathon win referenced in §1.2. |
| GAIACARE — e-commerce | `JoaquiinAguilar/GAIACARE` | — | Django + DRF + PostgreSQL + Docker + Nginx; school competition business idea. **Screenshot is a placeholder file.** |
| Math Solver Pro — Ecuaciones Diferenciales | `JoaquiinAguilar/Ecuaciones` | `ecuaciones.onrender.com/solver` | Django + SymPy + Tailwind + MathJax + localStorage. |
| Cubicle Management System | `JoaquiinAguilar/Biblioteca` | — | Django + SQLite + Tailwind; auth, dashboard, CSV reports. **Screenshot is a placeholder file.** |

### 1.6 Facts already stated on the site (keep unless corrected)
- Name: Joaquín Aguilar · Based in Chiapas, Mexico · Open to remote work
  worldwide; can relocate to Monterrey, NL.
- Contact: `joaquinaguilar492@outlook.com`, GitHub `JoaquiinAguilar`,
  LinkedIn `linkedin.com/in/joaquin-aguilar-ab3515216`.

---

## 2. Positioning

### 2.1 The problem to fix
The current site says *"Software Engineer & Backend Developer … currently
learning Node.js and Flutter"* and shows skill-percentage bars. A recruiter
reading that concludes: junior, student, unproven.

The CV supports a different read: **a full-stack engineer who has shipped a
mobile app to TestFlight, built a CFDI 4.0 invoicing system integrated with the
SAT, and built AWS Lambda + Azure AI pipelines in production.** That is the
story the site must tell in the first 5 seconds.

### 2.2 Headline candidates (pick one; do not ship all three)

| Option | Hero headline | Sub-line |
| --- | --- | --- |
| A (recommended) | **Full Stack Software Engineer — Python, Django, Flutter** | I build production backends and the mobile apps that talk to them. |
| B | **Backend & Mobile Engineer — Django · AWS · Flutter** | From relational schema to TestFlight build. |
| C | **Software Engineer — AI-ready backends** | Django + AWS Lambda + Azure AI, with a shipped mobile client. |

### 2.3 The three proof points that must appear above the fold
1. **Shipped a cross-platform app** (Flutter + Swift) through TestFlight beta.
2. **Built a CFDI 4.0 electronic invoicing system** with live SAT API
   integration.
3. **Built serverless AWS Lambda + Azure AI pipelines** for ERP ticket
   automation.

If any of these cannot be shown (confidentiality, no screenshot, no repo), say
so explicitly rather than hiding it — a described system with a clear
constraint is still credible.

### 2.4 What to delete from the current site
- All skill percentage bars (`views/about.ejs:52-134`). Replace with a grouped
  capability list: **Backend**, **Mobile**, **Cloud/AI**, **Data**, **Tooling**.
- "What I'm Learning" and "Goals" as *sections*. Fold genuine learning into one
  short line inside the About page.
- "Currently learning Node.js and Flutter" from the hero.
- The FAQ's generic questions; replace with recruiter questions (§4.4).
- Duplicate project descriptions that appear on both home and `/projects`
  (keep one canonical case study per project).

### 2.5 Tone rules
- First person, active voice, past tense for roles, present tense for
  capabilities.
- No adjectives that cannot be verified ("passionate", "robust", "seamless",
  "amazing"). The current copy is full of them.
- One concrete noun per sentence beats three abstractions.
- English is the primary language for hiring; Spanish must be a full
  translation, not a machine pass.

---

## 3. New information architecture

Keep the four existing routes (they are indexed and deployed), change what is
inside them.

| Route | Purpose | Must contain |
| --- | --- | --- |
| `/` | Convince in 20 seconds | Headline, sub-line, 3 proof points, availability, primary CTA (contact), secondary CTA (CV), 2–3 selected case studies, short capability list |
| `/projects` | Evidence | One case study per project: problem, role, stack, what I built, outcome, links. Real screenshots. |
| `/about` | Trust | Work history (3 roles, reverse chronological), credential, education, capability groups, languages, location/relocation |
| `/contact` | Convert | Email (with copy button), LinkedIn, GitHub, availability, timezone, what to include in a message, optional form only if a backend exists |

Optional later: `/cv` (PDF), `/writing` (only if there is real writing).

---

## 4. Content blocks to write

### 4.1 Hero (above the fold)
- Headline (from §2.2)
- Sub-line
- Three proof points (from §2.3) as short labelled items
- Availability line: `TODO(owner)` — e.g. "Available for full-time roles ·
  Remote or Monterrey" (confirm current status and wording)
- CTAs: **Contact** (primary), **Download CV** (secondary, needs a PDF — §5)
- No code block, no particles, no emoji.

### 4.2 Selected work (home + `/projects`)
Use this template for every project. Anything unknown stays `TODO(owner)`.

```markdown
## <Project name>
**Role:** <my role> · **When:** <dates> · **Stack:** <tech>
**Context:** <1–2 sentences: who/what/why>
**What I built:**
- <concrete thing I designed or implemented>
- <concrete thing>
- <concrete thing>
**Outcome:** <what changed — numbers if available, otherwise a factual statement>
**Links:** Repo · Live demo
**Screenshot:** <real image, 16:10 or 16:9, no placeholder>
```

Mapping of the current four projects is in §1.5. Decide per project whether it
is a **case study** (has a real outcome) or a **code sample** (school/hackathon
work) — do not present all four with equal weight.

### 4.3 Work history (`/about`)
Three roles, reverse chronological, each with 3–4 bullets taken from §1.
No percentages, no "skills acquired" lists.

### 4.4 Recruiter FAQ (replace the current one)
Answer only questions a recruiter actually asks:
1. Are you available, and from when?
2. Remote, hybrid, or on-site? Which timezone?
3. Do you need visa sponsorship / are you legally able to work in Mexico?
4. English level for technical discussion? `TODO(owner)`
5. Contract type you are looking for (full-time / contract)? `TODO(owner)`
6. Can you share code or a live system from the 3B or CENTER AI work?
   `TODO(owner)` — if NDA-bound, say "under NDA, happy to walk through the
   architecture in an interview".

### 4.5 Capability groups (replaces skill bars)
- **Backend:** Python, Django, Django REST Framework, Flask, Node.js, REST API
  design
- **Mobile:** Flutter, iOS (Swift), TestFlight release flow
- **Cloud & AI:** AWS Lambda, Azure OpenAI, Azure Document Intelligence,
  Azure Computer Vision, Docker
- **Data:** PostgreSQL, relational schema design, SQLite
- **Tooling:** Git, Linux, Nginx, Render, Coolify
- **Domain:** CFDI 4.0 electronic invoicing, SAT API integration, ERP ticket
  automation, biometric authentication

Only list what you can defend in an interview. Remove anything you would not
be comfortable being asked about.

---

## 5. Open questions for the user (`TODO(owner)`)

Nothing below may be guessed. Each item blocks a specific piece of content.

### Blocking the hero / about page
1. Current availability and the exact wording you want ("Available now", "Open
   to offers", etc.).
2. Are you open to relocation, and to where? (Site currently says Monterrey.)
3. English level you are comfortable claiming (e.g. "C1", "professional
   working proficiency") and whether you have a certificate.
4. Education: degree, institution, graduation year (the site says "Systems
   Engineer" with no school).
5. Do you want the CV as a downloadable PDF? If yes, provide it or approve
   generating one from this content.

### Blocking the case studies (metrics)
6. **3B mobile app:** platform(s) shipped, TestFlight testers or beta status,
   any store launch, team size, your exact ownership.
7. **3B invoicing system:** volume of invoices/documents processed, number of
   endpoints, whether it is in production for real taxpayers, error/validation
   handling you built.
8. **SAT integration:** which SAT services, sync vs async, retry/validation
   strategy.
9. **CENTER AI:** what the SaaS did, scale (users/tenants/rows), what you
   owned vs the Lead Architect.
10. **xenio.mx:** ticket volume processed per day/month, accuracy improvement
    from the AI extraction, latency or cost impact, size of the legacy PHP
    system migrated.
11. **Hackathon:** name, date, place, what the win was.

### Blocking the project screenshots
12. Real screenshots for **GAIACARE** and **Cubicle Management System** — these
    are currently text placeholder files and render broken in production.
13. A real **favicon** (currently a text placeholder).

### Nice to have
14. A short "how I work" paragraph (team size, code review, testing habits).
15. One or two testimonials or manager references (only with permission).
16. Whether any of the three roles must be anonymised (NDA).

---

## 6. Bilingual rules

- English is the default and the language recruiters will read.
- Spanish must be a complete, human-reviewed translation of the same content —
  not a partial fallback and not a different message.
- Store strings in one place (proposed: `data/i18n.js` or `locales/en.json` +
  `locales/es.json`) instead of inline ternaries in every view.
- Language selection must not create duplicate-content URLs. Two options, and
  the choice is still open (see `04-build-plan.md` §6 and `07-worklog-summary.md`
  Part F): keep `?lang=` **with** validation, canonical URLs and reciprocal
  `hreflang`, or move to `/es/…` prefix routes. Do not ship `?lang=` without the
  canonical/`hreflang` pair.
- Technical terms (Django, AWS Lambda, CFDI 4.0, SAT) stay untranslated in both
  languages.
