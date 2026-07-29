# Week 1 Implementation Plan — Foundation & Infrastructure

**Digital Product Store · Week 1 of 9**
**Derived from:** IMPLEMENTATION-PLAN-product-and-checkout.md §5 (Week 1) and BRD-product-and-checkout.md v3.0 (2026-07-28)
**Team:** 2 engineers (Architect/Implementer duties split by track, swap on review) · Lead approves all git submissions
**Budget:** 14.0 person-days (runs *over* the 10-day nominal capacity on purpose — see §7)

---

## 1. What Week 1 is for

Nothing customer-facing ships this week. Week 1 builds the ground every other week stands on: a deployable AWS stack, the data model, an SPA shell with a working router, and — just as important — the nine `GEN` baseline decisions, locked and written down so no later week has to reopen them.

By **Friday close**, the following are true:

- A CloudFormation stack deploys clean into a sandbox account, from a template in the repo — nothing clicked by hand.
- Five DynamoDB tables exist and round-trip a seed item each.
- The SPA shell serves from S3, and all five routes resolve client-side through `pushState` with no full reload.
- The Cognito admin pool rejects the unauthenticated and issues a JWT to a seeded admin.
- Private file storage is reachable only through a presigned, single-object URL — never a public path.
- Every `GEN-01…09` decision is encoded (as a flag, a config value, a test, or a documented constraint) and reviewed by both engineers.

If all six hold, Week 2 (Admin CRUD + Product Page identity) can start without waiting on anything.

---

## 2. Start these on Monday morning — they are *not* engineering time

Two dependencies are calendar time, not code, and they gate later weeks. If nobody kicks them off on day one, Weeks 4–6 slip regardless of how fast the engineering goes. Assign an owner Monday:

| Track | Why it must start now | Blocks |
|---|---|---|
| **Stripe account + business verification** (bank details, tax registration, enable Stripe Tax, USD, card, automatic receipts) | Stripe verification can take days to weeks. Test-mode work can proceed, but live settlement can't. | PAY-06 (Wk 4), PAY-07 / CO-03 (Wk 5), CONF-02 (Wk 6) |
| **DNS / domain + TLS cutover** | HTTPS redirect (GEN-09) and the deployed-stack checks want a real hostname; propagation is slow. | GEN-09 live check (this week), PAY-05 (Wk 5) |

These run alongside Weeks 1–4 without adding to the 9-week total — *only* if started day one.

---

## 3. Build order within the week

The three `INFRA` foundations have no prerequisites and start Monday in parallel. Everything else hangs off them. Arrows point prerequisite → dependent.

```
INFRA-01 (CFN base) ──┬─▶ INFRA-04 (Cognito admin pool)
                      ├─▶ INFRA-05 (Private S3 storage)
                      ├─▶ GEN-07 (currency/payment config)
                      └─▶ GEN-09 (security baseline)

INFRA-02 (DynamoDB) ──┬─▶ GEN-02 (product data model) ──┬─▶ GEN-04 (product-type flag)
                      └─▶ GEN-03 (operator model)       └─▶ GEN-05 (availability flag)

INFRA-03 (SPA shell) ─┬─▶ GEN-01 (page inventory)
                      ├─▶ GEN-06 (guest checkout)
                      └─▶ GEN-08 (responsive baseline)
```

**Reading it:** the two `M`-sized foundations (INFRA-01, INFRA-02) and the SPA shell (INFRA-03) are the long poles — they fill Mon–Thu. The `S`/`XS` tasks that depend on them land in the back half of the week, once their prerequisite is green.

---

## 4. Set these up before writing feature code (Monday AM, ~2 hrs, both engineers)

The red/green cadence and the Lead's git gate both assume this scaffolding exists. Stand it up first:

- **Repo + branch protection** — Lead is the sole merge approver; no commit ships without sign-off. Trunk with short-lived feature branches per task ID.
- **Test frameworks** — Jest for unit; DOM-testing-library for render/route assertions; a Lambda unit-test harness for backend handlers. This is the toolchain every week's red phase automates against.
- **CloudFormation as the only deploy path** — `build && deploy` scripts wired now; no console changes.
- **Sandbox AWS account** — target for this week's dry-runs and the live GEN-09 check.
- **Red/green working agreement** — each task starts with the pair agreeing the test proves the requirement (red), reviewed by whichever engineer *isn't* building it, *before* implementation (green) begins. No exceptions.

---

## 5. Day-by-day schedule

Assignments follow the source plan. **Engineer A** owns cloud infra + platform config (6.0 d nominal); **Engineer B** owns the data model + app shell + most GEN flags (8.0 d nominal). The imbalance is deliberate and is where this week's overrun concentrates — see §7 for how it's absorbed and the mid-week rebalance lever.

| | Mon | Tue | Wed | Thu | Fri |
|---|---|---|---|---|---|
| **Eng A** | INFRA-01 (CFN base) → | → INFRA-01 | INFRA-04 (Cognito) · INFRA-05 (S3) → | → INFRA-05 · GEN-09 (security) | GEN-07 · GEN-03 · buffer/rebalance |
| **Eng B** | INFRA-02 (DynamoDB) → | → INFRA-02 · GEN-02 | INFRA-03 (SPA shell) → | → INFRA-03 · GEN-01 · GEN-06 | GEN-04 · GEN-05 · GEN-08 |

**Sync points**

- **Tue EOD** — INFRA-01 and INFRA-02 green. This unblocks INFRA-04/05, GEN-07/09 (from -01) and GEN-02/03 (from -02). Confirm before Wednesday.
- **Thu EOD** — INFRA-03 green. GEN-01/06/08 unblocked. This is the latest safe moment for the rebalance call (§7).
- **Fri PM** — joint exit review against the §8 checklist; hand to Lead for the Week 1 approval gate.

---

## 6. Task detail cards

Each card: purpose, what gets produced, the **red** test written first, the **green** condition that closes it, and BRD traceability. Sizes: XS = 0.5 d, S = 1 d, M = 2 d.

### Infrastructure (the plumbing the BRD assumes but doesn't name)

---

**INFRA-01 — CloudFormation base stack** · `M` · Eng A · *no prerequisites*
Stand up the account skeleton: static-site S3 bucket, API Gateway stage, IAM roles, CloudWatch log groups. This is the parent every other resource attaches to.

- **Deliverables:** a versioned CFN template; a `deploy` script; the five base resource types live in the sandbox.
- **Red:** validate and dry-run the template against a checklist — site bucket, API Gateway stage, IAM roles, log groups all declared.
- **Green:** the stack deploys clean in a sandbox account and all five resource types exist.
- **Traces:** architecture baseline (plan §2); enables INFRA-04, INFRA-05, GEN-07, GEN-09.

---

**INFRA-02 — DynamoDB schema** · `M` · Eng B · *no prerequisites*
Create the five tables — `Products`, `Transactions`, `RecoveryAttempts`, `TaxCodeMappings`, `DownloadTokens` — with keys and indexes matching the data-model spec.

- **Deliverables:** table definitions in CFN; a seed script that writes+reads one item per table.
- **Red:** a schema test asserting each table's key schema and indexes match the spec.
- **Green:** tables exist via CFN, and the seed script round-trips one item through every table.
- **Traces:** architecture baseline (plan §2); enables GEN-02, GEN-03. The five tables map directly to later weeks (Transactions→PAY-03, DownloadTokens→DEL-02, RecoveryAttempts→DEL-07, TaxCodeMappings→ADMIN-08).

---

**INFRA-03 — SPA shell, client-side router, S3 deploy pipeline** · `M` · Eng B · *no prerequisites*
A single-page app shell on the static bucket, with a vanilla History-API router — no full reload between pages, ever.

- **Deliverables:** the shell; a `pushState` router covering the five in-scope routes; `build && deploy` publishing to S3.
- **Red:** a router test asserting all five page routes resolve to the right view with no full page reload.
- **Green:** `build && deploy` publishes to S3, and all five routes render through `pushState`.
- **Traces:** architecture baseline (plan §2); enables GEN-01, GEN-06, GEN-08. The five routes are the Product, Checkout, Confirmation, Recovery, and Admin pages (BRD §4).

---

**INFRA-04 — Cognito admin user pool** · `S` · Eng A · *needs INFRA-01*
The admin-only auth boundary. The customer path stays unauthenticated guest checkout throughout (GEN-06); this pool exists solely to gate the Admin Interface.

- **Deliverables:** a Cognito user pool in CFN; a seeded admin user.
- **Red:** an unauthenticated request to a Cognito-protected route is rejected.
- **Green:** a seeded admin user obtains a valid JWT from the pool.
- **Traces:** BRD ADMIN-04 (access control, built out Wk 2); architecture baseline auth (plan §2).

---

**INFRA-05 — Private S3 file/image storage + presigned-URL pattern** · `S` · Eng A · *needs INFRA-01*
A private bucket for source assets and generated archives. Nothing served from a public path — everything goes through a presigned, tokenized, Lambda-issued URL. This pattern is the seed of the whole DEL-02 download-security story.

- **Deliverables:** a private bucket (public access blocked) in CFN; a reference presigned-URL issuer.
- **Red:** a presigned URL is scoped to exactly one object key and expires.
- **Green:** a file uploaded via presigned URL is retrievable only that way, never through a public path.
- **Traces:** BRD DEL-02 (download security, Wk 7), ADMIN-05/06 (file & image management, Wks 6/3).

---

### GEN baseline decisions (small by design — flags, config, and documented constraints)

These aren't features; they're the settled parameters from BRD §8.1 encoded so later weeks can't relitigate them. Each ships alongside the infrastructure task that naturally carries it.

---

**GEN-01 — Application scope & page inventory** · `XS` · Eng B · *needs INFRA-03*
Pin the app to exactly the five in-scope pages — nothing more.

- **Red:** a route-inventory test enumerating exactly the five in-scope pages.
- **Green:** the route table matches BRD §4 scope — nothing extra, nothing missing.
- **Traces:** BRD GEN-01, §4 scope (no cart, no customer accounts, no shipping).

---

**GEN-02 — Product data model** · `S` · Eng B · *needs INFRA-02*
The `Product` record shape: title, vendor, price, type, description, images, files, availability.

- **Red:** a schema test asserting the Product record carries all of the above fields.
- **Green:** a product round-trips through create → store → read with every field intact.
- **Traces:** BRD GEN-02, glossary "Product"; feeds API-01 (Wk 2), ADMIN-01 (Wk 2).

---

**GEN-03 — Operator model (single-operator)** · `XS` · Eng A · *needs INFRA-02*
Single-operator store; vendor is a display label only. No Stripe Connect, ever.

- **Red:** a test asserting no Stripe Connect or connected-account object is ever created.
- **Green:** PaymentIntents are platform-account-only, confirmed in the Stripe test dashboard.
- **Traces:** BRD GEN-03, §7 constraints; guards PAY-06 (Wk 4).

---

**GEN-04 — Product type & digital-delivery flag** · `XS` · Eng B · *needs GEN-02*
Every product carries a `productType` (drives tax-code selection later); digital only, so no shipping/address fields anywhere.

- **Red:** creating a product with no `productType` is rejected.
- **Green:** the type field drives no shipping or address fields anywhere downstream.
- **Traces:** BRD GEN-04; sets up PAY-07 / ADMIN-08 (tax codes, Wks 5/4).

---

**GEN-05 — Availability flag & enforcement** · `XS` · Eng B · *needs GEN-02*
An `available: boolean`, default true. No quantity/stock field exists anywhere — this is a digital store.

- **Red:** an `available` field exists, defaults to true, and there's no quantity field anywhere on the record.
- **Green:** toggling the flag persists correctly with no quantity side-effect.
- **Traces:** BRD GEN-05; drives PP-07 (Wk 2) and ADMIN-03 (Wk 3).

---

**GEN-06 — Guest checkout (no customer accounts)** · `XS` · Eng B · *needs INFRA-03*
No customer-facing auth or sessions. The recovery page (DEL-04) is the only post-purchase self-service path.

- **Red:** a test asserting no customer-facing auth or session endpoints exist.
- **Green:** a full checkout completes with zero customer login calls.
- **Traces:** BRD GEN-06, §7 constraints.

---

**GEN-07 — Currency & payment methods (USD, cards)** · `XS` · Eng A · *needs INFRA-01*
USD settlement, card payments only.

- **Red:** a config test asserting the Stripe account is set to USD and card payments only.
- **Green:** the Stripe test dashboard shows USD settlement with card enabled.
- **Traces:** BRD GEN-07; feeds PAY-06 (Wk 4).

---

**GEN-08 — Responsive design & browser baseline** · `S` · Eng B · *needs INFRA-03*
Responsive from the start; primary target Chromium-based browsers. This week validates the *empty shell*; QA-RESP re-runs it against the finished app in Week 9.

- **Red:** breakpoint tests at 375 / 768 / 1024 px asserting no horizontal scroll, and single-column reflow below 600 px.
- **Green:** a manual pass confirms the same in Chrome and Edge.
- **Traces:** BRD GEN-08; re-verified by QA-RESP (Wk 9).

---

**GEN-09 — Security baseline (HTTPS redirect, CSP, sanitizer lib)** · `S` · Eng A · *needs INFRA-01*
HTTPS-only, a CSP header on every response, and the sanitizer library chosen now (it's what makes PP-08's rich-text render safe in Week 3).

- **Red:** HTTP requests redirect to HTTPS, and a CSP header is present on every response.
- **Green:** confirmed **live against the deployed stack**, not just the test harness.
- **Traces:** BRD GEN-09; underpins PP-08 sanitization (Wk 3) and PAY-05 (Wk 5). *Note:* the live HTTPS check depends on the DNS/TLS track from §2 — start it Monday.

---

## 7. Capacity, overrun, and the rebalance lever

Week 1 carries **14.0 person-days against 10 nominal** (2 engineers × 5 days). This overrun is planned, not a miss — standing up the environment is genuinely heavier than a typical week, and Weeks 8–9 run *under* capacity to absorb it as buffer rather than schedule risk.

The load is uneven: **Eng A ≈ 6 d, Eng B ≈ 8 d.** Eng B holds both `M` items that can't overlap for one person (INFRA-02 then INFRA-03) plus most GEN flags. Manage it like this:

- **Front-load the long poles.** INFRA-01/02 run Mon–Tue; the shell (INFRA-03) Wed–Thu. Keep the `S`/`XS` work in the back half where prerequisites are already green.
- **Rebalance lever (decide by Thu EOD):** if Eng B is trending past Friday, Eng A — who finishes the infra track lighter — picks up **GEN-08** (responsive baseline, `S`) or one of the GEN `XS` flags. GEN-08 only needs INFRA-03, which is green by Thursday, so the hand-off is clean and same-week.
- **No overtime is baked into these numbers.** They're shown as-is so a slipping day is visible immediately rather than smoothed away.

---

## 8. Friday exit checklist (hand to Lead for the Week 1 gate)

Both engineers review together, then the Lead approves the merge. Every box is a green condition from §6.

**Infrastructure**
- [ ] INFRA-01 — CFN stack deploys clean in sandbox; all five base resource types exist.
- [ ] INFRA-02 — five DynamoDB tables exist via CFN; seed item round-trips per table.
- [ ] INFRA-03 — `build && deploy` publishes to S3; all five routes resolve via `pushState`, no full reload.
- [ ] INFRA-04 — unauthenticated request rejected; seeded admin gets a valid JWT.
- [ ] INFRA-05 — presigned URL is single-key + expiring; file unreachable via any public path.

**Baseline decisions locked**
- [ ] GEN-01 — route inventory = exactly the five in-scope pages.
- [ ] GEN-02 — Product record carries all fields; round-trips intact.
- [ ] GEN-03 — no Stripe Connect / connected-account object anywhere.
- [ ] GEN-04 — `productType` required; no shipping/address fields downstream.
- [ ] GEN-05 — `available` boolean defaults true; no quantity field anywhere.
- [ ] GEN-06 — no customer auth/session endpoints; checkout completes with zero login calls.
- [ ] GEN-07 — Stripe test dashboard shows USD + card only.
- [ ] GEN-08 — no horizontal scroll at 375/768/1024; single-column below 600 px, in Chrome + Edge.
- [ ] GEN-09 — HTTPS redirect + CSP header confirmed **live on the deployed stack**; sanitizer library chosen.

**Non-engineering tracks (started Monday, status check Friday)**
- [ ] Stripe account + business verification in progress (owner named, submitted).
- [ ] DNS / domain + TLS cutover in progress (owner named, records filed).

---

*Scope note: requirement IDs and acceptance criteria are unchanged from BRD v3.0; sizing, sequencing, the daily schedule, and the INFRA-* supporting tasks are the implementation plan's addition. This document expands IMPLEMENTATION-PLAN §5 (Week 1) into working detail; the other eight weeks remain as summarized there.*
