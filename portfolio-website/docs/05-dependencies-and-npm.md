# 05 — Dependencies and npm

**Read-only audit. Nothing was installed, upgraded, or removed.** All commands
below were run to *inspect*; the proposed commands in §12 are for the user to
approve and run later.

---

## 1. Method

| Command | Purpose |
| --- | --- |
| `node -v`, `npm -v` | Environment |
| `cat package.json`, `python3 -c "json.load(open('package.json'))"` | Declared state |
| `npm ls --depth=0` (via lockfile) | Installed state |
| `npm outdated` | Available upgrades |
| `npm audit`, `npm audit --json` | Advisories |
| `npm audit fix --dry-run` | What a non-breaking fix *would* change |
| `grep -rn "dotenv\|process.env"` | Usage check |
| `npm view <pkg> …` | Registry metadata for upgrade targets |

Verified on 2026-12-09 against the local checkout at commit `c53c88d`.

---

## 2. Environment

| Item | Value |
| --- | --- |
| Node.js | **v26.13.1** |
| npm | **12.2.3** |
| Lockfile | `package-lock.json`, **lockfileVersion 3** |
| Install state | `node_modules/` present, 105 top-level directories |
| Dependency totals (`npm audit` metadata) | prod **87**, dev **27**, optional **1**, total **113** |
| Deploy target | Vercel (`vercel.json` with legacy `builds` + `routes`) |
| Node version on Vercel | **NOT VERIFIED** — check the Vercel project settings before writing `engines` |

---

## 3. Declared vs installed

`package.json`:

```json
"dependencies": {
  "dotenv": "^10.0.0",
  "ejs":    "^3.1.6",
  "express": "^4.17.1"
},
"devDependencies": {
  "nodemon": "^2.0.22"
}
```

| Package | Declared range | Installed | Latest | Wanted |
| --- | --- | --- | --- | --- |
| `express` | `^4.17.1` | **4.21.2** | 5.3.0 | **4.22.3** |
| `ejs` | `^3.1.6` | **3.1.10** | 7.0.2 | 3.1.10 (in range) |
| `dotenv` | `^10.0.0` | **10.0.0** | 18.0.10 | 10.0.0 (in range) |
| `nodemon` (dev) | `^2.0.22` | **2.0.22** | 3.1.14 | 2.0.22 (in range) |

The declared ranges are wide (`^4.17.1` allows anything `<5`). The installed
versions are simply older than the current patch releases — the lockfile is
what pins them.

---

## 4. Outdated packages — what each upgrade actually means

| Package | Current → Latest | Kind | Real-world impact for this project |
| --- | --- | --- | --- |
| `express` | 4.21.2 → **4.22.3** (wanted) | patch/minor, **non-breaking** | Clears the critical `proxy-addr` advisory and the `body-parser` / `qs` / `path-to-regexp` chain. **This is the important one.** |
| `express` | 4.21.2 → 5.3.0 (latest) | **major** | Requires Node ≥ 18 and rewrites routing internals (`path-to-regexp` v8). Route syntax and some middleware behaviour change. Do **not** do this in the same PR as visual work. |
| `ejs` | 3.1.10 → 7.0.2 | **major** | v7 ships dual CJS/ESM exports (`main` points at `./lib/cjs/ejs.js`). `require('ejs')` compatibility must be re-verified before adopting; the app calls `app.set('view engine', 'ejs')` and relies on Express's internal `require`. |
| `dotenv` | 10.0.0 → 18.0.10 | major | **Moot** — the package is never used (see §6). Remove it instead of upgrading it. |
| `nodemon` | 2.0.22 → 3.1.14 | **major** | Only a dev-time watcher. `node --watch` (built into Node ≥ 18.11, and this machine runs v26) removes the need for the package entirely, along with 3 advisories and ~27 dev dependencies. |

**Recommendation:** take `express` 4.22.3 now, drop `nodemon` and `dotenv`, and
defer the Express 5 and EJS 7 decisions until after the rebuild (P6.4/P6.5 in
`04-build-plan.md`).

---

## 5. Security audit — 11 advisories

`npm audit`: **1 critical, 9 high, 1 moderate.** `npm audit --json` metadata
confirms the counts and the 87/27/1/113 dependency split.

| Package | Severity | Vulnerable range | Advisory | Fix path |
| --- | --- | --- | --- | --- |
| `proxy-addr` | **critical** | 1.1.0 – 2.0.7 | GHSA-jqcg-44mw-7w3h — IP spoofing via IPv4-mapped IPv6 trust subnet | non-breaking (`npm audit fix`) |
| `express` | high | 4.0.0-rc1 – 4.22.2, 5.0.0-alpha.1 – 5.0.1 | depends on vulnerable `body-parser`, `path-to-regexp`, `qs` | non-breaking |
| `body-parser` | high | ≤ 1.20.8, 2.0.0-beta.1 – 2.0.2 | GHSA-v422-hmwv-36x6 (limit disables size enforcement), GHSA-27r3-jxmh-p828 (DoS via trailing compressed bytes) | non-breaking |
| `path-to-regexp` | high | < 0.1.13 | GHSA-37ch-88jc-xwx2 — ReDoS via multiple route parameters | non-breaking |
| `qs` | moderate | ≤ 6.16.0 | GHSA-w7fw-mjwx-w883, GHSA-6rw7-vpxm-498p, GHSA-q8mj-m7cp-5q26, GHSA-4mjr-xmp4-gh2g, GHSA-6pq8-jhm2-2vcw (DoS family) | non-breaking |
| `minimatch` | high | ≤ 3.1.3, 5.0.0 – 5.1.7 | GHSA-3ppc-4f35-3m26, GHSA-7r86-cg39-jmmj, GHSA-23c5-xmqv-rm74 (ReDoS) | non-breaking |
| `brace-expansion` | high | ≤ 1.1.20, 2.0.0 – 2.1.6 | GHSA-v6h2-p8h4-qcjw and 9 more (ReDoS / memory exhaustion) | non-breaking |
| `picomatch` | high | ≤ 2.3.1 | GHSA-3v7f-55p6-f55p (method injection), GHSA-c2c7-rcm5-vvqj (ReDoS) | non-breaking |
| `nodemon` | high | 2.0.19 – 2.0.22 | depends on `simple-update-notifier` | **major only** (`nodemon@3.1.14`) |
| `simple-update-notifier` | high | 1.0.7 – 1.1.0 | depends on vulnerable `semver` | **major only** |
| `semver` | high | 7.0.0 – 7.5.1 | GHSA-c2qf-rxjj-qqgw — ReDoS | **major only** |

### Dependency chains

```
express 4.21.2
├── body-parser 1.20.3 ── qs 6.13.0
├── proxy-addr 2.0.7          ← the critical one
└── path-to-regexp 0.1.12

nodemon 2.0.22
└── simple-update-notifier
    └── semver                ← dev-only, but still reported

minimatch / brace-expansion / picomatch
└── reached through nodemon's and filelist's trees
```

### Practical read

- The **critical** finding is real for a public site: `proxy-addr` is what
  Express uses to resolve `X-Forwarded-For`. Behind Vercel's proxy, a spoofed
  header can make the app trust the wrong client IP. The app does not currently
  use client IPs for anything (no rate limiting, no logging), so the *practical*
  risk today is low — but the fix is free and non-breaking, so there is no
  reason to keep it.
- The `minimatch` / `brace-expansion` / `picomatch` findings are **build-time
  and dev-time only**. They cannot be reached by a request to the site. They are
  noise for a production risk assessment, but they disappear anyway once
  `nodemon` is removed.
- Nothing in this list is an RCE or data-exposure issue. There is no emergency,
  but there is also no reason to leave 11 advisories on a site used to get hired.

---

## 6. Unused dependency

`dotenv` is declared and installed but **never required**:

```
app.js:7   const port = process.env.PORT || 3000;
```

`grep -rn "dotenv"` matches only `package.json:19` and
`package-lock.json:12,307,309`. There is no `.env` file in the repo and no
`require('dotenv')` anywhere.

**Decision needed (P6.3):** either delete the dependency, or actually use it
(`require('dotenv').config()` in `app.js` plus a committed `.env.example`). The
app currently works because Vercel injects `PORT`; on a local machine it falls
back to `3000`. Deleting is the lower-risk option.

---

## 7. What a non-breaking `npm audit fix` would change

Verified with `npm audit fix --dry-run` (nothing was written):

```
change express        4.21.2 => 4.22.3
change proxy-addr     2.0.7  => 2.0.8     ← clears the critical advisory
change body-parser    1.20.3 => 1.20.9
change qs             6.13.0 => 6.16.3
change path-to-regexp 0.1.12 => 0.1.13
change raw-body       2.5.2  => 2.5.3
change minimatch      3.1.2  => 3.1.5
change minimatch      5.1.6  => 5.1.9
change brace-expansion 1.1.11 => 1.1.22
change brace-expansion 2.0.1  => 2.1.8
change picomatch      2.3.1  => 2.3.2
change object-inspect 1.13.4 => 1.14.0
change side-channel   1.1.0  => 1.1.1
change side-channel-list 1.0.0 => 1.0.1
change es-object-atoms 1.1.1 => 1.1.2
change hasown         2.0.2  => 2.0.4
add    statuses       2.0.2
add    http-errors    2.0.1

added 4 packages, changed 16 packages, and audited 117 packages
```

**Result:** 8 of the 11 advisories (including the critical one) are cleared with
no source-code change. `express` stays on the 4.x line, so no route or
middleware behaviour changes.

**Still open afterwards:** `nodemon`, `simple-update-notifier`, `semver` — the
chain that npm only fixes with `--force` (a major bump of `nodemon`).

### Why `npm audit fix --force` must not be run unattended

`--force` will install `nodemon@3.1.14`, a semver-major change, and can rewrite
other resolutions in ways the operator did not intend. It is a decision, not a
cleanup command.

---

## 8. Recommended dependency plan

| Step | Action | Risk | Clears |
| --- | --- | --- | --- |
| D1 | `npm audit fix` (non-breaking) | Low | 8 advisories incl. the critical one |
| D2 | Remove `nodemon`; change `dev` script to `node --watch app.js` | Low | 3 advisories + ~27 dev deps |
| D3 | Remove `dotenv` (unused) | Low | 1 unused prod dep |
| D4 | Add `engines`, `private: true`, `check`/`test` scripts | Low | manifest hygiene |
| D5 | Evaluate Express 5 **after** the rebuild | **High** | future-proofing |
| D6 | Evaluate EJS 7 **after** the rebuild, verifying `require()` compatibility | **High** | future-proofing |

After D1–D4 the expected state is: **0 advisories**, 2 production dependencies
(`express`, `ejs`), 0 dev dependencies, and a `node --watch` dev loop.

### About `node --watch`

`node --watch` has been stable since Node 18.11/20; this machine runs Node
v26.13.1, so it is available. It restarts the process on file changes, which is
all `nodemon` was doing here. If a richer watcher is ever needed, `nodemon@3`
is the alternative — but it is not worth a dev dependency for a 4-page site.

---

## 9. Manifest and tooling gaps

| Gap | Evidence | Proposed fix |
| --- | --- | --- |
| No `engines` field | `package.json` has none | Pin to the Node range Vercel actually uses (verify first) |
| No `private: true` | `package.json` | Add it — prevents accidental publish |
| No test script | `scripts` has only `start` and `dev` | `node --test` smoke test for the 4 routes + 404 |
| No lint/format script | same | `eslint` + `prettier` behind a `check` script |
| No `.env.example` | no `.env*` file in repo | Add, documenting `PORT` (only variable read today) |
| `.gitignore` is one line | `node_modules/` only | Add `.env`, `.env.*`, `!.env.example`, `.vercel/`, `*.log`, `.DS_Store` |
| **`node_modules` is tracked in git** | 1 136 of 1 163 tracked files | `git rm -r --cached node_modules` in a **separate, reviewed commit**; do not rewrite history |
| `vercel.json` uses legacy `builds` + `routes` | `vercel.json` | Modernise in its own PR with a preview deployment |
| Root `readme.md` documents a contact-form backend that never existed | repo root | Rewrite or delete during P1 |

The tracked `node_modules` is the reason the repo has 1 163 files and a 2.1 MB
`.git`. It also means any dependency change produces a large, noisy diff that
hides real changes. Untracking it is a prerequisite for sane dependency work.

---

## 10. Dependencies to remove (not upgrade)

| Dependency | Where | Why |
| --- | --- | --- |
| **particles.js 2.0.0** | CDN, `views/partials/footer.ejs:48` | Unmaintained, initialised twice (audit F1), decorative, costs paint/CPU. Removed by design decision (`03` §6). |
| **Font Awesome 6.4.0** | CDN, `views/partials/header.ejs:15` | No SRI, and the CSS references the v5 family name (audit D2). Replace with a small inline-SVG icon set. |
| **nodemon** | `devDependencies` | Replaced by `node --watch`; source of 3 advisories. |
| **dotenv** | `dependencies` | Never required. |

After these, the site has **zero third-party runtime requests** — a real
security and performance win, and one less thing to break on deploy.

---

## 11. Dependencies worth adding (each needs a justification)

Nothing here is required. Add only when the corresponding phase needs it.

| Package | Phase | Why | Risk / note |
| --- | --- | --- | --- |
| `@fontsource/inter`, `@fontsource/inconsolata` | P2 | Self-hosted `woff2` fonts without hand-copying files. Fixes audit D1. | Adds ~1–2 MB to the repo if the whole package is vendored; prefer copying only the needed `woff2` files into `public/fonts/`. |
| `sharp` | P0/P4 | Convert the real screenshots to WebP at the right dimensions | **Build-time only**; do not add it as a runtime dependency of a serverless function |
| `helmet` | P4 | Security headers without hand-writing them | Sets a CSP by default that must be reviewed against the actual page |
| `compression` | P4 | gzip/brotli for HTML responses | Vercel may already compress; verify before adding |
| `express-rate-limit` | P4 | Only if a contact form is added | Needs `trust proxy` configured correctly, or it will rate-limit the proxy |
| `eslint`, `prettier` | P6 | Consistent code, a `check` script | Dev-only; do not let the lint config grow beyond the 20-file codebase |
| *(none)* for tests | P6 | `node --test` is built in | Do not add a test framework for 4 routes |
| `lighthouse`, `@axe-core/cli` | P5 | Evidence for `06-qa-checklist.md` | Run locally/CI; never as a runtime dependency |

**Anti-recommendation:** do not add a CSS framework, a bundler, a static-site
generator, or a component library to fix a design problem. The current
zero-build architecture is an asset (`01` §1); the "vibecoded" look comes from
content and styling decisions, not from the absence of tooling.

---

## 12. Proposed commands (do not run without approval)

Each block is a proposal. Run them one at a time, on a branch, and verify after
each.

```bash
# D0 — inspect only (safe, already run)
npm outdated
npm audit
npm audit fix --dry-run

# D1 — non-breaking security fix
git switch -c rebuild/p6-deps
npm audit fix
npm audit                       # expect the nodemon chain to remain
npm ls --depth=0
npm start                       # smoke test: all four routes still 200

# D2 — drop nodemon
npm uninstall nodemon
# then change package.json: "dev": "node --watch app.js"

# D3 — drop dotenv
npm uninstall dotenv

# D4 — hygiene
# add "engines", "private": true, "check" and "test" scripts by hand
npm ci                          # verify a clean install from the lockfile
```

Verification after every step:

```bash
npm ci
node app.js &                   # or: npm run dev
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/projects
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/about
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/contact
curl -s -o /dev/null -w '%{http_code}\n' http://localhost:3000/nope   # expect 404
npm audit
```

Never run, without an explicit instruction:

```bash
npm audit fix --force           # installs nodemon@3.1.14 (major)
npm install -g <anything>       # pollutes the machine, not the project
git push --force                # never
```

---

## 13. Facts that must be re-verified before acting

These were read from the registry during this audit and can change:

- `express@5.3.0` engine requirement (Node ≥ 18) and its exact dependency set.
- `ejs@7.0.2` `exports`/`main` layout and whether `require('ejs')` still works
  with Express's internal loader.
- `dotenv@18` and `nodemon@3.1.14` behaviour.
- The Node version configured on the Vercel project (needed for `engines`).

Re-run `npm view <pkg> version engines main type exports --json` immediately
before the corresponding PR.
