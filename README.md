# Kolt Adams

I treat trust as an engineering problem.

Fractional CTO and product engineer, Las Vegas / New York. I design and build products end to end, from architecture to interface to infrastructure. I build with AI coding agents; the architecture, the review and the final call are mine. Full case studies at [koltadams.com](https://koltadams.com) — this page is the engineer's cut.

| System | State | Evidence |
|---|---|---|
| [koltstable.com](https://koltstable.com) | live | 180 KB bundle · 96 Lighthouse · search <50 ms |
| [torenapp.com](https://torenapp.com) | private beta | 100 interactions · 41 substances · clinician-gated |
| [inklingapp.org](https://inklingapp.org) | TestFlight | 46/46 eval profiles · 0 personal data |
| Verso | invite-only | 3 collections · every value sourced · 0 prices sent to guests |
| Serendip | private | live the day its domain was bought · details withheld deliberately |
| Midlife | private beta | live the day after its first commit · customers walled off in Postgres |
| [lopudmanagement.com](https://lopudmanagement.com) | live | static · 0 runtime dependencies · client work |

*As of Dec 2026.*

---

### Kolt's Table — [koltstable.com](https://koltstable.com)

Seasonal cooking platform. Solo, six months, 1,500+ commits. CI/CD on GitHub Actions, zero-downtime deploys. Source is private; the product is not.

- **The site rotates itself.** A seasonal config drives homepage, navigation, produce guides, and editorial by month. No manual updates.
- **20-job intelligence network, not 20 crons.** Jobs trigger and inform each other through a dependency graph with tracked causal links (SEO audit → description polish; trending detection → auto-feature). Content lifecycle uses 7d/30d engagement moving averages and linear-regression decay to predict unfeature dates.
- **Every AI write is gated.** All proposals land in one review queue with side-by-side diff, Levenshtein-based change-magnitude confidence scoring, and a full audit trail. Apply writes to the database only after human approval.
- **Two-stage recipe entry.** Sonnet parses raw text in ~2 s; Opus classifies across 100+ filters under strict only-what's-written rules.
- **Search.** Ingredient-aware with synonym groups, plus Claude-interpreted natural-language queries compiled to structured filters. Sub-50 ms via PostgreSQL GIN indexes.
- **Platform.** 180 KB production bundle (NYT Cooking ships 380). 60+ normalized tables. Docker + GitHub Actions zero-downtime deploys. Redis, Elasticsearch, New Relic.

React 19 · TypeScript · Node · PostgreSQL · Redis · Docker · Claude · Gemini

---

### Toren — [torenapp.com](https://torenapp.com)

Native iOS supplement and longevity tracker. Private beta.

- **Content is AI-drafted, clinician-gated, schema-enforced.** A database-level constraint makes it structurally impossible to publish a high-severity interaction warning backed only by preliminary evidence. The invariant lives in the migration, not in reviewer discretion.
- **100 published interaction records across 41 substances**, each reviewed by a licensed physician. Seven of 107 were retracted and the systematic errors behind them fixed at the source. Pharmacist completeness review gates public launch.
- **Nightly biometric ingestion** from Oura and Apple HealthKit, with per-source retention honoring each provider's data terms.
- **Evidence-graded** — every claim carries its evidence level, and the UI shows it.

SwiftUI · HealthKit · Node · PostgreSQL · Cloudflare Access · Claude

---

### Inkling — [inklingapp.org](https://inklingapp.org)

Mental-health screening orientation. Helps someone decide whether what they're feeling is worth a professional conversation. Never a diagnosis.

- **Two model stages.** Free-text routing to a validated screener (GAD-7, PHQ-9, PCL-5, others) or straight to crisis support; then plain-language, non-diagnostic reflection of results.
- **Eval-driven.** 46-profile classification suite at 100%, with a crisis-detection floor that held through every prompt revision and 42 out-of-scope guards against misrouting. Prompts that didn't clear the floor didn't ship.
- **Accountless, on-device, zero PII.** Crisis support one tap from every screen.

React Native · Expo · TypeScript · Cloudflare Workers · Claude

---

### Verso

Private registrar, market desk and archive for a collection of photography, collectible design and books held by three owners. Solo, six weeks, 270+ commits; in use since Nov 1, 2026. Source and site are private; walkthrough on request.

- **The model reads; plain code decides.** Claude turns invoices, wire confirmations, lot pages, results pages and alert emails into fields through JSON-schema structured outputs. Whether a sale counts, and which piece it belongs to, is decided by tested rules.
- **Rules that guess only suggest.** In week six, matching rules that edited data on their own began undoing each other. Now one query decides what is coming up at auction, a lot's own page outranks any inference, and every rule-driven change to which piece a sale belongs to waits for an owner's yes, logged under their name so no rule moves it again.
- **A value you can defend.** Only the same print (image, process and size) sold after purchase sets a value; for design, the same model; for a book, its own edition. Every value links to its sale. Lots match on artist, fuzzy title with digits held exact (#13a is not #13b), kind of object, size, process and perceptual image hash.
- **No unsourced output.** A link a model returns survives only if the search actually returned it. Invented links fail tests by design.
- **Permissions at the data layer.** Owner, advisor, guest. Guest queries are built from a field allowlist, so a price is never fetched for a guest. Share links carry a scope, a 24 h–7 d clock that starts at first open, and a per-link device cap; advisors get an emailed second factor. Magic links and passkeys.
- **Members-only data, no passwords.** A bookmarklet hands over the page a signed-in owner is viewing, with three transports for sites with strict CSP or isolated windows.
- **Paperwork that files itself.** A wire confirmation finds the invoice it paid by payee and amount to the cent, and marks each piece on it paid. Insurance schedules, appraiser catalogues, estate packs and wall labels export as PDFs.
- **Long AI work behind a 100 s proxy.** Reading runs in the background with polling and resume; long pages are split and read three parts at a time.
- **Platform.** Next.js App Router with Server Components, 76 Postgres tables via Drizzle, R2 behind short-lived signed URLs, four-width JPEG/WebP derivatives with blurhash, 28 scheduled jobs, nightly off-site backups. 735 unit tests, including a golden test for every matching mistake found in production, and 240 Playwright checks on desktop and phone, including a second owner's run proving private pieces never show.

Next.js · React 19 · TypeScript · PostgreSQL · Drizzle · Cloudflare R2 · Claude · Exa

---

### Midlife

Inventory and resale app for collectors: watches, leather goods and cars. Private beta; v1 live the day after the first commit.

- **One app, many houses.** Everything a customer owns is reached through one path that drops to a Postgres role able to see a single house. A forgotten filter returns nothing extra, and a test fails if a new table is left outside the wall.
- **The app drafts, a person confirms.** Claude reads photos and receipts; guesses stay marked until someone checks them, and a paper counts for nothing until it's filed.
- **Money is whole cents,** and every total traces back to a line on a filed paper. Prices and history are append-only: the app's own database role can't change them.
- **Buyer pages are built field by field from an allowlist,** and plates and serial numbers are covered in the image file itself. A test plants secrets and must stay green.
- **Cut-outs run on our own server** in a worker thread, so heavy image work never stalls a page. 128 unit tests and a full browser walk on every push.

Next.js 16 · React 19 · TypeScript · PostgreSQL (row-level security) · Drizzle · Cloudflare R2 · Claude

---

### Lopud Management — [lopudmanagement.com](https://lopudmanagement.com)

Client work under a hard identity-guideline brief. No framework, no analytics, no cookie banner. Static files, a Makefile, and a Playwright screenshot-diff verifier so a stylesheet change can't regress a page nobody looked at.

---

### env-doctor — [npm](https://www.npmjs.com/package/@koltvictor/env-doctor)

[![npm](https://img.shields.io/npm/v/@koltvictor/env-doctor?color=cb3837&logo=npm)](https://www.npmjs.com/package/@koltvictor/env-doctor)

Zero-dependency CLI. Scans source for `process.env` usage, diffs against `.env.example`, reports missing, undocumented, and unused vars. Exits `1` on issues, so it drops into CI.

---

**kolt@koltadams.com** · [koltadams.com](https://koltadams.com) · [LinkedIn](https://linkedin.com/in/koltadams)
