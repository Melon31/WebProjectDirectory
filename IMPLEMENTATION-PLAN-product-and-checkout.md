# Implementation Plan — Digital Product Store

**Derived from:** BRD-product-and-checkout.md v3.0 (2026-07-28)
**Audience:** Architect + Implementer (2-engineer delivery team), Lead (git approval)
**Status:** Proposed build sequence — 9 weekly deliveries

<<<<<<< HEAD
This plan takes all 51 BRD requirements and lays them out as a dependency graph, then splits that graph into nine one-week deliveries for a team of two engineers. Every requirement is built test-first: a red phase (write the test, agree it with the architect) before a green phase (build it until the test passes).

It doesn't replace `PLAN-product-and-checkout.md`, an earlier workstream-based draft written against BRD v1.4. This document is newer, targets the current v3.0 baseline, and adds the scheduling detail — weekly sequencing, T-shirt sizes, day counts — that the earlier draft didn't have.

*How to read this document:* §1–2 set the ground rules. §3 shows the whole build as one graph. §4 is a flat lookup table if you just need an ID's size or prerequisite. §5 is the actual week-by-week plan, written to be read straight through — start there if you want the substance.
=======
> This plan sequences all 51 BRD requirements into an acyclic dependency graph, split into nine 1-week deliveries for a team of exactly two engineers, built under test-driven development (red phase → green phase per week). It supersedes nothing in `PLAN-product-and-checkout.md` (an earlier workstream-based draft against BRD v1.4) — it's a delivery-scheduling view against the current v3.0 baseline, with T-shirt sizing and calendar estimates the earlier draft didn't carry.
>>>>>>> f01f3a13ac42a94bee41d61e14a3cd2e42fa4e32

---

## 1. Method & assumptions

<<<<<<< HEAD
The BRD's Section 5 defines three roles — Architect, Implementer, Lead. This plan is staffed by exactly **two engineers**, so they split Architect/Implementer duties by track and swap on review: whoever isn't writing a given week's code reviews its red-phase tests before green-phase work starts. The Lead's git-approval gate sits outside engineering capacity and isn't counted in the day estimates.

**Capacity.** Two engineers, five days each, is 10 person-days of nominal weekly capacity. Week 1 (standing up the environment) and Week 6 (the 1 GB upload/archive pipeline) run over that on purpose — they're genuinely heavier — and Weeks 8–9 run under it, so the overrun is absorbed as buffer rather than becoming schedule risk.

**T-shirt sizes.** Each size is a person-day budget that covers both TDD phases together — writing and reviewing the red-phase test, then building and approving the green-phase implementation:

| Size | Budget |
|---|---|
| XS | 0.5 day |
| S | 1 day |
| M | 2 days |
| L | 3 days |
| XL | 5 days |

**Red/green cadence.** Each week starts with the pair agreeing that week's tests (red), automated as much as possible on an existing JS framework — Jest, DOM-testing-library for render assertions, plus Lambda unit tests for the backend. Only once the architect and implementer agree the tests actually prove the week's requirements does implementation begin (green). Every requirement in every week has both phases spelled out in §5 — no exceptions.

**Tasks the BRD doesn't name.** Six `INFRA-*`/`API-*` line items are added on top of the 51 BRD requirements. They aren't BRD IDs — they're the concrete AWS plumbing every downstream requirement needs to exist first (the S3 bucket, the DynamoDB tables, the router). They're sized and scheduled exactly like BRD requirements throughout.

**GEN-01…09.** These are baseline decisions, not user-facing features, so they're small and land in Week 1 alongside whichever infrastructure task encodes them — GEN-05's availability flag ships with the DynamoDB schema, for instance, rather than as its own separate effort later.

## 2. Architecture baseline

Fixed by the brief; every dependency in this plan assumes it.

- **Front end** — a single-page app on a static-website-hosted S3 bucket. A vanilla JS History-API router handles all page transitions client-side; there's never a full reload between pages.
- **Back end** — AWS Lambda behind API Gateway, one function per bounded operation: product read, product write, checkout session, Stripe webhook, download-token issuance, recovery lookup.
- **Data** — DynamoDB, five tables: `Products`, `Transactions`, `RecoveryAttempts`, `TaxCodeMappings`, `DownloadTokens`.
- **Files** — a private S3 bucket holding source assets and generated ZIP archives. Nothing is served from a public path; everything goes through a presigned, tokenized Lambda-issued URL.
- **Auth** — a Cognito user pool, but only for the Admin Interface. The customer path stays unauthenticated guest checkout throughout — there's no login system to build on that side.
- **Payments & tax** — Stripe's embedded Payment Element plus Stripe Tax. No Stripe Connect anywhere in the integration.
- **Deployment** — CloudFormation for all of the above. Nothing gets clicked into existence by hand.

## 3. Dependency graph

Every node below is one BRD requirement or supporting engineering task, colored by the week it's scheduled in. Arrows point from prerequisite to dependent, top to bottom, so nothing depends on something drawn below it. This is the same graph the register (§4) and the weekly sheets (§5) are built from — nothing here is simplified or summarized.

```mermaid
flowchart TD
  subgraph W1["Week 1 · Foundation"]
    INFRA01["INFRA-01<br/>CFN base stack"]
    INFRA02["INFRA-02<br/>DynamoDB schema"]
    INFRA03["INFRA-03<br/>SPA shell + router"]
    INFRA04["INFRA-04<br/>Cognito admin pool"]
    INFRA05["INFRA-05<br/>Private S3 storage"]
    GEN01["GEN-01<br/>Page inventory"]
    GEN02["GEN-02<br/>Product data model"]
    GEN03["GEN-03<br/>Operator model"]
    GEN04["GEN-04<br/>Product type flag"]
    GEN05["GEN-05<br/>Availability flag"]
    GEN06["GEN-06<br/>Guest checkout"]
    GEN07["GEN-07<br/>Currency/payment cfg"]
    GEN08["GEN-08<br/>Responsive baseline"]
    GEN09["GEN-09<br/>Security baseline"]
  end

  subgraph W2["Week 2 · Catalog core"]
    API01["API-01<br/>Product read API"]
    ADMIN04["ADMIN-04<br/>Access control"]
    ADMIN01["ADMIN-01<br/>Product CRUD"]
    PP01["PP-01<br/>Page assembly"]
    PP09["PP-09<br/>Layout"]
    PP04["PP-04<br/>Title font"]
    PP05["PP-05<br/>Vendor name"]
    PP06["PP-06<br/>Price"]
    PP07["PP-07<br/>Purchase button"]
  end

  subgraph W3["Week 3 · Rich content"]
    ADMIN06["ADMIN-06<br/>Image management"]
    ADMIN02["ADMIN-02<br/>Rich-text editor"]
    ADMIN03["ADMIN-03<br/>Availability toggle"]
    PP02["PP-02<br/>Main image window"]
    PP03["PP-03<br/>Thumbnail strip"]
    PP08["PP-08<br/>Description render"]
  end

  subgraph W4["Week 4 · Checkout shell"]
    PAY01["PAY-01<br/>Stripe processor"]
    PAY06["PAY-06<br/>Stripe account cfg"]
    PAY02["PAY-02<br/>Payment Element"]
    CO05["CO-05<br/>Pay button"]
    CO01["CO-01<br/>Checkout assembly"]
    CO04["CO-04<br/>Line items"]
    CO02["CO-02<br/>Subtotal"]
    CO06["CO-06<br/>Email collection"]
    ADMIN08["ADMIN-08<br/>Tax-code mapping"]
  end

  subgraph W5["Week 5 · Tax + outcomes"]
    PAY07["PAY-07<br/>Auto tax-code"]
    PAY05["PAY-05<br/>PCI/HTTPS"]
    PAY04["PAY-04<br/>Decline handling"]
    CO03["CO-03<br/>Total (Stripe Tax)"]
    PAY03["PAY-03<br/>Success handling"]
  end

  subgraph W6["Week 6 · Confirm + vault"]
    ADMIN05["ADMIN-05<br/>File management"]
    CONF01["CONF-01<br/>Confirmation page"]
    CONF02["CONF-02<br/>Email receipt"]
    DEL01["DEL-01<br/>Download link"]
    DEL06["DEL-06<br/>Receipt-number capture"]
  end

  subgraph W7["Week 7 · Secure delivery"]
    DEL02["DEL-02<br/>Token security"]
    DEL08["DEL-08<br/>Large downloads"]
    DEL09["DEL-09<br/>ZIP packaging"]
    DEL03["DEL-03<br/>Link validity"]
  end

  subgraph W8["Week 8 · Recovery"]
    DEL04["DEL-04<br/>Recovery page"]
    DEL05["DEL-05<br/>Failure handling"]
    DEL07["DEL-07<br/>Abuse protection"]
    DEL10["DEL-10<br/>Retention policy"]
  end

  subgraph W9["Week 9 · Hardening"]
    ADMIN07["ADMIN-07<br/>Txn visibility"]
    V02["V-02<br/>Tax-code launch check"]
    V03V["V-03<br/>Cross-browser check"]
    E2E["E2E<br/>Full regression"]
    QARESP["QA-RESP<br/>Responsive close-out"]
  end

  INFRA01 --> INFRA04
  INFRA01 --> INFRA05
  INFRA03 --> GEN01
  INFRA02 --> GEN02
  INFRA02 --> GEN03
  GEN02 --> GEN04
  GEN02 --> GEN05
  INFRA03 --> GEN06
  INFRA01 --> GEN07
  INFRA03 --> GEN08
  INFRA01 --> GEN09

  GEN02 --> API01
  INFRA04 --> ADMIN04
  GEN02 --> ADMIN01
  ADMIN04 --> ADMIN01
  API01 --> PP01
  GEN08 --> PP01
  PP01 --> PP09
  PP01 --> PP04
  PP01 --> PP05
  PP01 --> PP06
  PP01 --> PP07
  GEN05 --> PP07

  ADMIN01 --> ADMIN06
  INFRA05 --> ADMIN06
  ADMIN01 --> ADMIN02
  ADMIN01 --> ADMIN03
  GEN05 --> ADMIN03
  PP01 --> PP02
  ADMIN06 --> PP02
  PP02 --> PP03
  ADMIN06 --> PP03
  PP01 --> PP08
  ADMIN02 --> PP08
  GEN09 --> PP08

  INFRA01 --> PAY01
  PAY01 --> PAY06
  PAY06 --> PAY02
  PAY02 --> CO05
  PP07 --> CO05
  PP07 --> CO01
  CO01 --> CO04
  CO04 --> CO02
  CO01 --> CO06
  ADMIN01 --> ADMIN08

  ADMIN08 --> PAY07
  PAY06 --> PAY07
  PAY02 --> PAY05
  GEN09 --> PAY05
  PAY02 --> PAY04
  CO02 --> CO03
  PAY07 --> CO03
  PAY02 --> PAY03
  CO05 --> PAY03

  ADMIN01 --> ADMIN05
  INFRA05 --> ADMIN05
  PAY03 --> CONF01
  PAY06 --> CONF02
  PAY03 --> CONF02
  CONF01 --> DEL01
  PAY03 --> DEL06
  CONF01 --> DEL06

  ADMIN05 --> DEL02
  DEL01 --> DEL02
  DEL02 --> DEL08
  ADMIN05 --> DEL09
  DEL02 --> DEL09
  DEL02 --> DEL03

  DEL06 --> DEL04
  DEL02 --> DEL04
  DEL02 --> DEL05
  DEL04 --> DEL07
  DEL04 --> DEL10
  DEL09 --> DEL10
  ADMIN01 --> DEL10

  DEL06 --> ADMIN07
  DEL07 --> ADMIN07
  PAY07 --> V02
  ADMIN08 --> V02
  DEL02 --> V03V
  ADMIN07 --> E2E
  PP09 --> QARESP
  CO01 --> QARESP

  style W1 fill:#eef2f0,stroke:#5b7a70,color:#1c2b26
  style W2 fill:#eef1f5,stroke:#5a6f8a,color:#1c2733
  style W3 fill:#f2eef5,stroke:#7a5b8a,color:#2b1c33
  style W4 fill:#f5eeef,stroke:#8a5b64,color:#331c21
  style W5 fill:#f5f1ee,stroke:#8a715b,color:#332a1c
  style W6 fill:#f5f5ee,stroke:#8a8a5b,color:#33331c
  style W7 fill:#f1f5ee,stroke:#718a5b,color:#2a331c
  style W8 fill:#eef5f2,stroke:#5b8a71,color:#1c332a
  style W9 fill:#eef4f5,stroke:#5b7f8a,color:#1c2e33
```

## 4. Requirement lookup table

A flat index — every ID, its prerequisites, and its size, in delivery order. Use this for a quick lookup; use §5 for the actual narrative plan and its red/green tests.
=======
The BRD's Section 5 defines three roles — Architect, Implementer, Lead. This plan is staffed by exactly **two engineers**, so the two split Architect/Implementer duties per track and swap on review: whoever is not writing a given week's code reviews its red-phase tests before green-phase work starts. The Lead's git-approval gate sits outside engineering capacity and isn't counted in the estimates below.

- **Capacity.** 2 engineers × 5 working days = 10 person-days of nominal weekly capacity. Week 1 (environment stand-up) and Week 6 (the 1 GB upload/archive pipeline) run over this by design; Weeks 8–9 run under, absorbing that overflow as buffer rather than schedule risk.
- **T-shirt sizing.** Each size is a person-day budget covering *both* TDD phases — red-phase test authoring/architect review and green-phase implementation/approval — for that one requirement:

  | Size | Budget |
  |---|---|
  | XS | 0.5 day |
  | S | 1 day |
  | M | 2 days |
  | L | 3 days |
  | XL | 5 days |

- **Red/green cadence.** Within each week: the pair drafts and agrees the week's tests first (red), automated as much as possible against an existing JS unit-testing framework (Jest, DOM-testing-library for render assertions, plus Lambda unit tests), then implements to green. Each week below lists its red-phase test focus and green-phase exit condition.
- **Non-BRD prerequisites.** Six `INFRA-*`/`API-*` tasks are added — not BRD IDs, but the concrete AWS work every downstream requirement stands on. They're sized and sequenced like BRD requirements and appear in the register (§4).
- **GEN-01…09.** Baseline decisions rather than user-facing surfaces; sized small and scheduled in Week 1 alongside the infra task that encodes them (e.g. GEN-05's availability flag lands with the DynamoDB schema).

## 2. Architecture baseline

Fixed by the brief; every prerequisite edge below assumes it.

- **Front end** — single-page app on a static-website-hosted S3 bucket; vanilla JS History API router; all page transitions are client-side, no full reloads.
- **Back end** — AWS Lambda behind API Gateway, one function per bounded operation (product read/write, checkout session, webhook receiver, download-token issuance, recovery lookup).
- **Data** — DynamoDB: `Products`, `Transactions`, `RecoveryAttempts`, `TaxCodeMappings`, `DownloadTokens`.
- **Files** — private S3 bucket for source assets and generated ZIP archives, served only through presigned, tokenized Lambda-issued URLs (never a public/static path).
- **Auth** — Cognito user pool for the Admin Interface only; the customer path stays unauthenticated guest checkout throughout.
- **Payments/tax** — Stripe embedded Payment Element + Stripe Tax; no Stripe Connect.
- **Deployment** — CloudFormation stack(s) for all of the above; no manually-clicked resources.

## 3. Dependency graph (epic level)

Each week is a subgraph of parallel work; arrows are the prerequisite edges that force sequencing. Requirement-by-requirement edges are in the register (§4).

```mermaid
flowchart LR
  subgraph W1["Week 1 · Foundation"]
    INFRA["AWS infra: S3, API GW,\nDynamoDB, Cognito"]
    GEN["Baseline decisions\nGEN-01…09"]
  end
  subgraph W2["Week 2 · Catalog core"]
    ADMINCORE["Admin: product CRUD + auth gate"]
    PPCORE["Product Page: identity block"]
  end
  subgraph W3["Week 3 · Rich content"]
    ADMINMEDIA["Admin: images + rich-text editor"]
    PPMEDIA["Product Page: gallery + description"]
  end
  subgraph W4["Week 4 · Checkout shell"]
    PAYSETUP["Stripe account + Payment Element"]
    COSHELL["Checkout: summary + email"]
  end
  subgraph W5["Week 5 · Tax + outcomes"]
    TAX["Tax-code mapping + Stripe Tax total"]
    OUTCOMES["Success / decline handling"]
  end
  subgraph W6["Week 6 · Confirm + vault"]
    FILES["Admin: file + archive management"]
    CONFIRM["Confirmation page + receipt capture"]
  end
  subgraph W7["Week 7 · Secure delivery"]
    TOKEN["Tokenized downloads + packaging"]
    LARGE["Range requests + link expiry"]
  end
  subgraph W8["Week 8 · Recovery"]
    RECOVER["Recovery page + abuse protection"]
    RETAIN["Retention + version policy"]
  end
  subgraph W9["Week 9 · Hardening"]
    VIS["Transaction visibility"]
    VERIFY["V-01…V-03 + end-to-end QA"]
  end

  INFRA --> ADMINCORE
  INFRA --> PPCORE
  GEN --> ADMINCORE
  GEN --> PPCORE
  ADMINCORE --> ADMINMEDIA
  PPCORE --> PPMEDIA
  ADMINMEDIA --> PPMEDIA
  PPCORE --> PAYSETUP
  PAYSETUP --> COSHELL
  COSHELL --> TAX
  PAYSETUP --> OUTCOMES
  TAX --> FILES
  OUTCOMES --> CONFIRM
  ADMINMEDIA --> FILES
  FILES --> TOKEN
  CONFIRM --> TOKEN
  TOKEN --> LARGE
  TOKEN --> RECOVER
  CONFIRM --> RECOVER
  LARGE --> RETAIN
  RECOVER --> RETAIN
  RETAIN --> VIS
  RECOVER --> VERIFY
  TAX --> VERIFY
```

## 4. Full requirement register

Every BRD requirement and supporting engineering task, its prerequisites, and its size, in delivery order.
>>>>>>> f01f3a13ac42a94bee41d61e14a3cd2e42fa4e32

| Wk | ID | Requirement | Prerequisites | Size |
|---|---|---|---|---|
| 1 | INFRA-01 | CloudFormation base stack (S3 site, API Gateway, IAM, CloudWatch) | — | M |
| 1 | INFRA-02 | DynamoDB schema (Products, Transactions, RecoveryAttempts, TaxCodeMappings, DownloadTokens) | — | M |
| 1 | INFRA-03 | SPA shell, client-side router, S3 deploy pipeline | — | M |
| 1 | INFRA-04 | Cognito admin user pool | INFRA-01 | S |
| 1 | INFRA-05 | Private S3 file/image storage + presigned URL pattern | INFRA-01 | S |
| 1 | GEN-01 | Application scope & page inventory | INFRA-03 | XS |
| 1 | GEN-02 | Product data model | INFRA-02 | S |
| 1 | GEN-03 | Operator model (single-operator) | INFRA-02 | XS |
| 1 | GEN-04 | Product type & digital-delivery flag | GEN-02 | XS |
| 1 | GEN-05 | Availability flag & enforcement | GEN-02 | XS |
| 1 | GEN-06 | Guest checkout (no customer accounts) | INFRA-03 | XS |
| 1 | GEN-07 | Currency & payment methods (USD, cards) | INFRA-01 | XS |
| 1 | GEN-08 | Responsive design & browser baseline | INFRA-03 | S |
| 1 | GEN-09 | Security baseline (HTTPS redirect, CSP, sanitizer lib) | INFRA-01 | S |
| 2 | API-01 | Product read API (Lambda + API Gateway) | GEN-02 | S |
| 2 | ADMIN-04 | Admin access control (Cognito login gate) | INFRA-04 | S |
| 2 | ADMIN-01 | Product management CRUD | GEN-02, ADMIN-04 | L |
| 2 | PP-01 | Product Page purpose / single-page assembly | API-01, GEN-08 | S |
| 2 | PP-09 | Product Page layout (two-region, responsive) | PP-01 | S |
| 2 | PP-04 | Product title (Impact, Arial fallback) | PP-01 | S |
| 2 | PP-05 | Vendor name styling | PP-01 | XS |
| 2 | PP-06 | Price display | PP-01 | XS |
| 2 | PP-07 | Purchase button (availability-aware, direct-to-checkout) | PP-01, GEN-05 | S |
| 3 | ADMIN-06 | Image management (upload/reorder/remove) | ADMIN-01, INFRA-05 | M |
| 3 | ADMIN-02 | Rich-text description editor | ADMIN-01 | M |
| 3 | ADMIN-03 | Availability control toggle | ADMIN-01, GEN-05 | S |
| 3 | PP-02 | Main image window (1024×1024, fill & crop) | PP-01, ADMIN-06 | M |
| 3 | PP-03 | Additional-images thumbnail strip | PP-02, ADMIN-06 | S |
| 3 | PP-08 | Description rendering & sanitization | PP-01, ADMIN-02, GEN-09 | M |
| 4 | PAY-01 | Stripe as sole payment processor | INFRA-01 | S |
| 4 | PAY-06 | Stripe account configuration (USD, cards, tax, receipts) | PAY-01 | S |
| 4 | PAY-02 | Embedded Stripe Payment Element integration | PAY-06 | M |
| 4 | CO-05 | Green Pay button (embeds Payment Element) | PAY-02, PP-07 | M |
| 4 | CO-01 | Checkout Page purpose / assembly | PP-07 | S |
| 4 | CO-04 | Order summary / line items | CO-01 | S |
| 4 | CO-02 | Subtotal display | CO-04 | XS |
| 4 | CO-06 | Email address collection & validation | CO-01 | S |
| 4 | ADMIN-08 | Product-type ↔ tax-code mapping (config CRUD) | ADMIN-01 | M |
| 5 | PAY-07 | Automatic tax-code assignment by product type | ADMIN-08, PAY-06 | L |
| 5 | PAY-05 | Security & PCI compliance verification | PAY-02, GEN-09 | S |
| 5 | PAY-04 | Failed / declined-payment handling | PAY-02 | S |
| 5 | CO-03 | Total display (Stripe Tax) | CO-02, PAY-07 | M |
| 5 | PAY-03 | Successful-payment handling (server-side confirm, webhook) | PAY-02, CO-05 | L |
| 6 | ADMIN-05 | Digital file management (upload, chunked/resumable, 1GB cap) | ADMIN-01, INFRA-05 | XL |
| 6 | CONF-01 | Confirmation page | PAY-03 | M |
| 6 | CONF-02 | Email receipt (Stripe) verification | PAY-06, PAY-03 | S |
| 6 | DEL-01 | Download link on Confirmation Page | CONF-01 | S |
| 6 | DEL-06 | Recovery inputs & receipt-number capture (V-01) | PAY-03, CONF-01 | M |
| 7 | DEL-02 | Download link security (tokenized, attachment disposition) (V-03) | ADMIN-05, DEL-01 | L |
| 7 | DEL-08 | Large downloads (range requests, timeout sizing) | DEL-02 | M |
| 7 | DEL-09 | Product packaging (ZIP archive, generate-once caching) | ADMIN-05, DEL-02 | L |
| 7 | DEL-03 | Download link validity (30-day / 12-month recovery window) | DEL-02 | M |
| 8 | DEL-04 | Self-service download recovery page | DEL-06, DEL-02 | L |
| 8 | DEL-05 | Delivery failure handling | DEL-02 | S |
| 8 | DEL-07 | Recovery abuse protection & privacy (rate limiting) | DEL-04 | L |
| 8 | DEL-10 | Version policy & retention safeguards | DEL-04, DEL-09, ADMIN-01 | M |
| 9 | ADMIN-07 | Transaction & recovery visibility | DEL-06, DEL-07 | M |
| 9 | V-02 | Tax-code mapping validated against live Stripe Tax codes | PAY-07, ADMIN-08 | S |
| 9 | V-03-verify | Cross-browser attachment-disposition verification pass | DEL-02 | S |
| 9 | E2E | End-to-end regression: purchase → delivery → recovery, all target browsers | ADMIN-07 | L |
| 9 | QA-RESP | Responsive / cross-browser QA close-out (GEN-08) | PP-09, CO-01 | S |

## 5. Weekly delivery sheets

<<<<<<< HEAD
This is the plan. Each week opens with what a customer or operator can actually do once it ships, then who's building what, then — requirement by requirement — the test written first and the condition that closes it out.

---

### Week 1 — Foundation & infrastructure

**14.0 person-days.** Nothing customer-facing ships this week; it's the ground everything else stands on. By Friday, the AWS account has a working stack, a data model, a router, and every baseline decision (GEN-01…09) is locked in so no later week has to relitigate them.

**Engineer A** — INFRA-01 (M), INFRA-05 (S), INFRA-04 (S), GEN-07 (XS), GEN-09 (S), GEN-03 (XS)
**Engineer B** — INFRA-02 (M), INFRA-03 (M), GEN-01 (XS), GEN-02 (S), GEN-04 (XS), GEN-05 (XS), GEN-06 (XS), GEN-08 (S)

**INFRA-01 — CloudFormation base stack** *(M)*
Red: validate and dry-run the CFN template against a checklist — site bucket, API Gateway stage, IAM roles, log groups.
Green: the stack deploys clean in a sandbox account and all five resource types exist.

**INFRA-02 — DynamoDB schema** *(M)*
Red: a schema test asserting each table's key schema and indexes match the data-model spec.
Green: the tables exist via CFN, and a seed script writes and reads one item per table.

**INFRA-03 — SPA shell, router, deploy pipeline** *(M)*
Red: a router test asserting all five page routes resolve to the right view with no full page reload.
Green: `build && deploy` publishes to S3, and all five routes render through `pushState`.

**INFRA-04 — Cognito admin pool** *(S)*
Red: an unauthenticated request to a Cognito-protected route is rejected.
Green: a seeded admin user can obtain a valid JWT from the pool.

**INFRA-05 — Private S3 file storage** *(S)*
Red: a presigned URL is scoped to exactly one object key and expires.
Green: a file uploaded via presigned URL is retrievable only that way, never through a public path.

**GEN-01 — Page inventory** *(XS)*
Red: a route-inventory test enumerating exactly the five in-scope pages.
Green: the route table matches BRD §4 scope — nothing extra, nothing missing.

**GEN-02 — Product data model** *(S)*
Red: a schema test — the Product record carries title, vendor, price, type, description, images, files, and availability.
Green: a product round-trips through create, store, and read with every field intact.

**GEN-03 — Operator model** *(XS)*
Red: a test asserting no Stripe Connect or connected-account object is ever created.
Green: PaymentIntents are platform-account-only, confirmed in the Stripe test dashboard.

**GEN-04 — Product type flag** *(XS)*
Red: creating a product with no `productType` is rejected.
Green: the type field drives no shipping or address fields anywhere downstream.

**GEN-05 — Availability flag** *(XS)*
Red: an `available: boolean` field exists, defaults to true, and there's no quantity field anywhere on the record.
Green: toggling the flag persists correctly with no quantity side-effect.

**GEN-06 — Guest checkout** *(XS)*
Red: a test asserting no customer-facing auth or session endpoints exist.
Green: a full checkout completes with zero customer login calls.

**GEN-07 — Currency & payment methods** *(XS)*
Red: a config test asserting the Stripe account is set to USD and card payments only.
Green: the Stripe test dashboard shows USD settlement with card enabled.

**GEN-08 — Responsive baseline** *(S)*
Red: breakpoint tests at 375 / 768 / 1024px asserting no horizontal scroll, and single-column reflow below 600px.
Green: a manual pass confirms the same in Chrome and Edge.

**GEN-09 — Security baseline** *(S)*
Red: HTTP requests redirect to HTTPS, and a CSP header is present on every response.
Green: confirmed live against the deployed stack, not just the test harness.

---

### Week 2 — Catalog core: Admin CRUD & Product Page identity

**10.0 person-days.** By Friday, an operator can create a bare product, and a customer can load its URL and see title, vendor, price, and a purchase action. No images, no rich text, no checkout yet.

**Engineer A — Admin** — API-01 (S), ADMIN-04 (S), ADMIN-01 (L)
**Engineer B — Product Page** — PP-01 (S), PP-09 (S), PP-04 (S), PP-05 (XS), PP-06 (XS), PP-07 (S)

**API-01 — Product read API** *(S)*
Red: `GET /products/{id}` returns 200 with the full product shape for a seeded id, 404 for an unknown one.
Green: deployed behind API Gateway; the live integration test passes.

**ADMIN-04 — Access control** *(S)*
Red: an unauthenticated request to `/admin/*` redirects to login and exposes no data.
Green: a seeded operator logs in and reaches the Admin shell in the deployed stack.

**ADMIN-01 — Product CRUD** *(L)*
Red: create/edit/delete tests, including the DEL-10d warning when deleting a product with an active entitlement.
Green: an operator creates, edits, and removes a product end-to-end through the Admin UI.

**PP-01 — Page assembly** *(S)*
Red: loading a product URL renders images, title, vendor, price, purchase action, and description together, with no extra navigation.
Green: the same check passes against a real seeded product on the deployed page.

**PP-09 — Layout** *(S)*
Red: image area left / info block right at desktop width; single column, no overlap, below 600px.
Green: visually confirmed across the target viewports.

**PP-04 — Title font** *(S)*
Red: Impact renders when the web font loads; Arial renders when the font file is blocked.
Green: both states confirmed in Chrome and Edge.

**PP-05 — Vendor name** *(XS)*
Red: computed style — light gray, lighter weight than the title.
Green: matches the design spec on the live page.

**PP-06 — Price display** *(XS)*
Red: price renders as `$X.XX`, bold, smaller than the title, exactly matching the stored value.
Green: confirmed against three price values, including a non-round one like $4.99.

**PP-07 — Purchase button** *(S)*
Red: clicking Purchase navigates to Checkout at quantity 1 with no cart screen; the button is disabled with a notice when the product is unavailable.
Green: both the available and unavailable states confirmed live.

**Week close:** a seeded product renders correctly, and CRUD round-trips through the Admin UI.

---

### Week 3 — Rich content: images, description, availability

**10.0 person-days.** By Friday, products carry a real photo gallery and a formatted description, and the operator can flip availability and watch the storefront react to it.

**Engineer A — Admin** — ADMIN-06 (M), ADMIN-02 (M), ADMIN-03 (S)
**Engineer B — Product Page** — PP-02 (M), PP-03 (S), PP-08 (M)

**ADMIN-06 — Image management** *(M)*
Red: upload several images, reorder them, remove one; the first image becomes the default main image.
Green: confirmed against a live product with three or more images.

**ADMIN-02 — Rich-text editor** *(M)*
Red: headings, bold/italic, a list, a link, line breaks, and an embedded image survive a save-and-reload round trip with no loss.
Green: content authored in Admin renders identically on the Product Page.

**ADMIN-03 — Availability toggle** *(S)*
Red: toggling unavailable disables Purchase and shows a notice live; toggling back restores the flow with nothing re-entered.
Green: confirmed on a live product.

**PP-02 — Main image window** *(M)*
Red: the window measures 1024×1024 at desktop width; a non-square image crops edge-to-edge without reshaping the window; it stays square at 375px.
Green: confirmed with a real 1920×1080 source image.

**PP-03 — Thumbnail strip** *(S)*
Red: three images render exactly three thumbnails, and clicking one swaps the main image with no reload; one image renders zero thumbnails.
Green: confirmed against both product shapes.

**PP-08 — Description sanitization** *(M)*
Red: a stored-XSS payload (`<script>`, `onerror=`) never executes on render.
Green: rich content with headings, lists, links, and images renders with matching formatting, and the injected script stays inert.

**Week close:** PP-01…09 all pass — the Product Page section of the BRD is fully closed.

---

### Week 4 — Checkout shell & Stripe wiring

**11.5 person-days.** By Friday, the Checkout Page has real line items, email capture, and an embedded Stripe Payment Element. No real payment is submitted yet — that's Week 5.

**Engineer A — Stripe integration** — PAY-01 (S), PAY-06 (S), PAY-02 (M), CO-05 (M)
**Engineer B — Checkout page** — CO-01 (S), CO-04 (S), CO-02 (XS), CO-06 (S), ADMIN-08 (M)

**PAY-01 — Stripe as sole processor** *(S)*
Red: every completed transaction appears in the Stripe Dashboard, and no second processor is wired in.
Green: confirmed via a real Stripe test-mode transaction.

**PAY-06 — Stripe account configuration** *(S)*
Red: a config check against the Stripe account — USD, card, Stripe Tax, automatic receipts.
Green: confirmed in the Stripe Dashboard settings.

**PAY-02 — Embedded Payment Element** *(M)*
Red: the Payment Element renders in-page with no redirect; a test credit card and a test debit card both complete.
Green: both card types confirmed in Stripe test mode.

**CO-05 — Pay button** *(M)*
Red: the button renders green beneath the total, and the card fields are genuine Payment Element components (checked via DOM/iframe inspection), not custom inputs.
Green: a successful test payment redirects to Confirmation.

**CO-01 — Checkout assembly** *(S)*
Red: the Checkout Page shows a cost breakdown and a payment action together, for the product carried over from the Product Page.
Green: confirmed via a full Product → Checkout navigation.

**CO-04 — Line items** *(S)*
Red: the line-item list shows product, quantity "1", and unit price, above the subtotal.
Green: confirmed against a seeded checkout session.

**CO-02 — Subtotal** *(XS)*
Red: the subtotal equals the product price and excludes tax.
Green: confirmed for a billing address in a taxable jurisdiction.

**CO-06 — Email collection** *(S)*
Red: an invalid email blocks submission with a message; a valid one attaches to the PaymentIntent/Customer object.
Green: confirmed via the Stripe Dashboard for a test transaction.

**ADMIN-08 — Tax-code mapping config** *(M)*
Red: an operator can create or edit a type-to-tax-code mapping with no deployment; publishing a product with an unmapped type is blocked.
Green: confirmed live with two mapped types and one deliberately unmapped type.

---

### Week 5 — Tax calculation & payment outcomes

**10.0 person-days.** By Friday, a real Stripe test-card payment succeeds end-to-end with the correct tax applied, or fails cleanly with a path to retry.

**Engineer A — Tax & compliance** — PAY-07 (L), PAY-05 (S), PAY-04 (S)
**Engineer B — Totals & confirmation** — CO-03 (M), PAY-03 (L)

**PAY-07 — Automatic tax-code assignment** *(L)*
Red: two different product types produce two distinct Stripe Tax codes on their respective PaymentIntents.
Green: confirmed in the Stripe Dashboard for both.

**PAY-05 — PCI / HTTPS compliance** *(S)*
Red: a network trace of a full checkout shows raw card data reaching only Stripe domains, never our backend; HTTP requests redirect to HTTPS.
Green: confirmed via a real browser network trace.

**PAY-04 — Decline handling** *(S)*
Red: a Stripe test decline card produces a clear on-page message and a retry path, with no download link or receipt produced.
Green: confirmed end-to-end with a real decline card.

**CO-03 — Total display** *(M)*
Red: the total equals subtotal plus the Stripe Tax amount, positioned beneath the subtotal, and updates when the billing jurisdiction changes.
Green: confirmed for two different jurisdictions.

**PAY-03 — Successful-payment handling** *(L)*
Red: a manipulated client-side redirect without genuine server confirmation never produces a working download link; a genuine payment reaches Confirmation with a working link and triggers the receipt email.
Green: confirmed via webhook / server-side PaymentIntent retrieval on a real test purchase.

**Closes V-02 (partial):** two product types now produce two distinct Stripe Tax codes. Full validation against Stripe's live tax-code list happens in Week 9, once every product type is accounted for.

---

### Week 6 — Confirmation page & the file vault

**11.0 person-days.** By Friday, purchased files have somewhere real to live in whatever structure the operator arranges, and a customer who's just paid lands on a Confirmation Page showing their receipt number.

**Engineer A — File management** — ADMIN-05 (XL)
**Engineer B — Confirmation** — CONF-01 (M), CONF-02 (S), DEL-01 (S), DEL-06 (M)

**ADMIN-05 — Digital file management** *(XL)*
Red: an upload that would exceed the 1 GB cumulative cap is rejected, showing current usage and remaining allowance, with no partial save; an interrupted large upload resumes rather than restarting.
Green: confirmed with a real near-1 GB multi-file upload, including a simulated network drop.

**CONF-01 — Confirmation page** *(M)*
Red: after a successful payment, the page shows product, quantity, price, tax-inclusive total, and receipt number, plus the download link, a link to recovery, and the version-policy text.
Green: confirmed against a real completed test purchase.

**CONF-02 — Email receipt** *(S)*
Red: a config check — the receipt email is enabled, contains the receipt number, and never contains a download link.
Green: confirmed via a real Stripe test receipt email.

**DEL-01 — Download link on Confirmation** *(S)*
Red: exactly one download link is shown, with file name, type, and size displayed before the click.
Green: confirmed for both a single-file and a multi-file seeded product.

**DEL-06 — Receipt-number capture** *(M)*
Red: the receipt number is captured and stored at payment time and shown on Confirmation; under a simulated Stripe delay, the page updates once the number becomes available instead of showing it blank.
Green: confirmed via a delayed-availability fixture.

**Closes V-01:** the DEL-06 delayed-availability fixture confirms the page updates once Stripe populates the receipt number, rather than ever displaying a blank or placeholder value.

---

### Week 7 — Secure, resumable delivery

**10.0 person-days.** By Friday, the download link is a real tokenized endpoint with attachment disposition, it survives a full 1 GB transfer, and multi-file products package correctly.

**Engineer A — Token security** — DEL-02 (L), DEL-08 (M)
**Engineer B — Packaging & expiry** — DEL-09 (L), DEL-03 (M)

**DEL-02 — Download link security** *(L)*
Red: two purchases produce non-sequential tokens; a direct storage-path request returns 403/404; a token from one transaction can't open another transaction's file; a renderable bare file (HTML, PDF, image) triggers Save As instead of rendering in the browser.
Green: all four checks confirmed live, in Chrome and Edge.

**DEL-08 — Large downloads** *(M)*
Red: a paused-and-resumed range-request download continues from the interrupted byte; a full 1 GB transfer over a throttled connection completes with no timeout.
Green: confirmed with `curl -C -` and a throttled-connection run.

**DEL-09 — ZIP packaging** *(L)*
Red: a two-or-more-file product downloads as a single `.zip` that extracts to a product-named folder with the operator's structure preserved; a one-file product downloads bare, no wrapper; the archive hash stays stable across two purchases of an unmodified product and only changes after a file edit.
Green: confirmed against both product shapes, plus an edit-then-redownload case.

**DEL-03 — Link validity window** *(M)*
Red: a link used on day 29 succeeds; the same link after day 30 fails with a clear expiry message; recovery reissues a link at month 11 but not after month 12; a download already in flight at the expiry boundary still completes.
Green: confirmed with clock-shifted test fixtures.

**Closes V-03:** the DEL-02 renderable-file test confirms Save-As behavior across representative file types in both Chrome and Edge.

---

### Week 8 — Recovery & retention

**9.0 person-days.** By Friday, a customer who lost their Confirmation Page can still get their file for up to 12 months, and the operator can't accidentally strand a paying customer with a careless edit or deletion.

**Engineer A — Recovery page** — DEL-04 (L), DEL-05 (S)
**Engineer B — Abuse & retention** — DEL-10 (M), DEL-07 (L)

DEL-07 needs DEL-04's endpoint to exist first. Engineer B starts it once Engineer A's recovery route lands, typically mid-week — a same-week hand-off rather than one that waits for a week boundary.

**DEL-04 — Recovery page** *(L)*
Red: the page is reachable with no login from Confirmation, from site navigation, and from an expired-link message; a correct email-plus-receipt-number pair within 12 months returns a working link to the current version; the same pair after 12 months returns a clear end-of-window message instead.
Green: confirmed end-to-end with a real recovered download.

**DEL-05 — Delivery failure handling** *(S)*
Red: a simulated missing file or storage outage shows a clear message with links to support and recovery, and logs the incident; no transaction is ever left with neither a successful delivery record nor a logged failure.
Green: confirmed via a forced-failure fixture, checked against the Admin log.

**DEL-07 — Abuse protection** *(L)*
Red: a valid-email-wrong-receipt attempt and a wholly invalid-email attempt return byte-identical generic messages; repeated failed attempts from one IP trigger escalating delay, a challenge, or a block; both outcomes are logged.
Green: confirmed with a scripted, repeated-attempt run.

**DEL-10 — Retention & version policy** *(M)*
Red: replacing a product's file, then using an existing recovery link, delivers the new content; marking a product unavailable or removing it from the catalog doesn't break existing links inside the window; deleting a product with an active entitlement triggers a confirmation dialog that aborts cleanly on cancel.
Green: confirmed against all three scenarios live.

---

### Week 9 — Visibility & launch hardening

**8.0 person-days.** By Friday, the operator can answer a customer question without opening the Stripe Dashboard, and every design-time verification the BRD flagged in §9 is formally closed before anything ships.

**Engineer A — Admin visibility** — ADMIN-07 (M), V-03 (S), QA-RESP (S)
**Engineer B — Launch verification** — V-02 (S), E2E (L)

**ADMIN-07 — Transaction & recovery visibility** *(M)*
Red: the Admin Interface lists completed transactions — product, amount, email, timestamp, receipt number — matching the Stripe Dashboard, plus a recovery-attempt log and a manual link-reissue action.
Green: confirmed by cross-checking one live transaction against its Stripe Dashboard record.

**V-02 — Tax-code launch check** *(S)*
Red: an audit script comparing every supported product type's tax code against Stripe Tax's current published code list.
Green: every supported type resolves to a currently valid code, and publishing an unmapped type is still blocked.

**V-03 — Cross-browser attachment check** *(S)*
Red: a scripted download of one representative file per renderable type — HTML, PDF, image, plus one non-renderable type — in both Chrome and Edge, asserting Save As every time.
Green: all representative types pass in both browsers.

**E2E — Full regression** *(L)*
Red: a scripted full-journey test — Product Page → Checkout → payment → Confirmation → download → recovery — run against both target browsers.
Green: the full journey passes clean with no manual intervention, on both.

**QA-RESP — Responsive close-out** *(S)*
Red: re-run GEN-08's breakpoint sweep, but against the finished app rather than the empty shell, at 375 / 600 / 768 / 1024px.
Green: no overlap and no horizontal scroll anywhere in the finished app, at any tested breakpoint.

**Closes V-01, V-02, V-03.** All three BRD §9 design-time verifications are formally re-run and signed off by both engineers before the Lead approves the release build.

---
=======
### Week 1 — Foundation & infrastructure (14.0 person-days)

Stand up the AWS substrate everything else depends on, and lock in GEN-01…09 so downstream weeks never revisit them. No BRD acceptance criteria ship this week — it's pure enabling work.

- **Engineer A:** INFRA-01 (M), INFRA-05 (S), INFRA-04 (S), GEN-07 (XS), GEN-09 (S), GEN-03 (XS)
- **Engineer B:** INFRA-02 (M), INFRA-03 (M), GEN-01 (XS), GEN-02 (S), GEN-04 (XS), GEN-05 (XS), GEN-06 (XS), GEN-08 (S)
- **Red:** CFN stack diffs against a checklist (bucket policy, GW routes, table keys) — the harness itself is the deliverable under test in Week 2.

### Week 2 — Catalog core: Admin CRUD & Product Page identity (10.0 person-days)

An operator can create a bare product record; a customer can load its URL and see title, vendor, price, and a purchase action. No images, rich text, or checkout yet.

- **Engineer A (Admin):** API-01 (S), ADMIN-04 (S), ADMIN-01 (L)
- **Engineer B (Product Page):** PP-01 (S), PP-09 (S), PP-04 (S), PP-05 (XS), PP-06 (XS), PP-07 (S)
- **Red:** Jest + DOM-testing-library specs for PP-01/04/05/06/09 acceptance criteria; Lambda unit tests for ADMIN-01/04 against a seeded table.
- **Green exit:** a seeded product renders correctly and CRUD round-trips through the Admin UI.

### Week 3 — Rich content: images, description, availability (10.0 person-days)

Products carry a real gallery and a formatted description; the operator can flip availability and see the storefront react.

- **Engineer A (Admin):** ADMIN-06 (M), ADMIN-02 (M), ADMIN-03 (S)
- **Engineer B (Product Page):** PP-02 (M), PP-03 (S), PP-08 (M)
- **Red:** viewport-resize and crop assertions for PP-02/03; a stored-XSS payload fixture for PP-08's sanitization test.
- **Green exit:** PP-01…09 all pass, closing the Product Page BRD section entirely.

### Week 4 — Checkout shell & Stripe wiring (11.5 person-days)

The Checkout Page exists with real line items, email capture, and an embedded Stripe Payment Element — payment isn't submitted for real yet.

- **Engineer A (Stripe integration):** PAY-01 (S), PAY-06 (S), PAY-02 (M), CO-05 (M)
- **Engineer B (Checkout page):** CO-01 (S), CO-04 (S), CO-02 (XS), CO-06 (S), ADMIN-08 (M)
- **Red:** Stripe test-mode fixtures (test cards) wired into Jest via mocked PaymentIntents; ADMIN-08's tests seed two product types with distinct mappings ahead of Week 5.

### Week 5 — Tax calculation & payment outcomes (10.0 person-days)

A real Stripe test-card payment succeeds end-to-end with correct tax, or fails cleanly with a retry path.

- **Engineer A (Tax & compliance):** PAY-07 (L), PAY-05 (S), PAY-04 (S)
- **Engineer B (Totals & confirmation):** CO-03 (M), PAY-03 (L)
- **Closes V-02 (partial)** — two product types now produce two distinct Stripe Tax codes on their PaymentIntents; full launch validation against Stripe's live code list happens in Week 9.
- **Red:** two-product-type PaymentIntent diff test for PAY-07; a decline-card fixture for PAY-04; a network-trace assertion (no card data to our backend) for PAY-05.

### Week 6 — Confirmation page & the file vault (11.0 person-days)

Purchased files have somewhere real to live, in whatever structure the operator wants; the customer lands on a Confirmation Page that shows their receipt number.

- **Engineer A (File management):** ADMIN-05 (XL)
- **Engineer B (Confirmation):** CONF-01 (M), CONF-02 (S), DEL-01 (S), DEL-06 (M)
- **Closes V-01** — a simulated delay in Stripe's receipt-number availability is handled by DEL-06c's polling/late-render behavior rather than a blank field.
- **Red:** resumable-upload interruption test and a cumulative-size-cap test for ADMIN-05; a delayed-receipt-number fixture for DEL-06/V-01.

### Week 7 — Secure, resumable delivery (10.0 person-days)

The download link is a real, tokenized, attachment-disposed endpoint that survives a 1 GB transfer and packages multi-file products correctly.

- **Engineer A (Token security):** DEL-02 (L), DEL-08 (M)
- **Engineer B (Packaging & expiry):** DEL-09 (L), DEL-03 (M)
- **Closes V-03** — a bare-file download of each representative renderable type (HTML, PDF, image) triggers Save-As in Chrome and Edge rather than in-page rendering.
- **Red:** a `curl -C -` resume test for DEL-08; a direct-storage-path 403/404 test and a cross-transaction token test for DEL-02; an archive-hash-stability test for DEL-09.

### Week 8 — Recovery & retention (9.0 person-days)

A customer who lost their Confirmation Page can still get their file, safely, for 12 months — and the operator can't accidentally orphan a paying customer.

- **Engineer A (Recovery page):** DEL-04 (L), DEL-05 (S)
- **Engineer B (Abuse & retention):** DEL-10 (M), DEL-07 (L)
- DEL-07 depends on DEL-04's endpoint existing — Engineer B starts it once Engineer A's recovery route lands mid-week, a same-week hand-off rather than a week-boundary one.
- **Red:** a same-response test for valid-email/wrong-receipt vs. invalid-email (anti-enumeration) for DEL-07; a delete-with-active-entitlement confirmation-dialog test for DEL-10d.

### Week 9 — Visibility & launch hardening (8.0 person-days)

The operator can see what's happened without opening the Stripe Dashboard, and every design-time verification in BRD §9 is formally closed before ship.

- **Engineer A (Admin visibility):** ADMIN-07 (M), V-03 (S), QA-RESP (S)
- **Engineer B (Launch verification):** V-02 (S), E2E (L)
- **Closes V-01, V-02, V-03** — all three BRD §9 design-time verifications are formally re-run and signed off by both engineers before the Lead approves the release build.
>>>>>>> f01f3a13ac42a94bee41d61e14a3cd2e42fa4e32

## 6. Time estimate

| Metric | Value |
|---|---|
| Total effort (both engineers, red + green combined) | 93.5 person-days |
| Average effort per engineer | ~46.75 person-days |
| Calendar duration, 2 engineers in parallel | 9 weeks (45 working days) |
<<<<<<< HEAD
| Equivalent duration, one engineer alone | ~94 working days (~19 weeks) |

| Week | Person-days |
|---|---|
| 1 — Foundation | 14.0 |
| 2 — Catalog core | 10.0 |
| 3 — Rich content | 10.0 |
| 4 — Checkout shell | 11.5 |
| 5 — Tax & outcomes | 10.0 |
| 6 — Confirm & vault | 11.0 |
| 7 — Secure delivery | 10.0 |
| 8 — Recovery | 9.0 |
| 9 — Hardening | 8.0 |

Weeks 1 and 6 run over nominal capacity — environment stand-up and the 1 GB file pipeline are genuinely heavier than a typical week. Weeks 8 and 9 run under it by design, so that overrun gets absorbed as launch-hardening buffer instead of turning into schedule risk. None of these numbers assume overtime; they're shown as-is so a slipping week is visible immediately rather than smoothed away.

**Not counted above:** Stripe account and business verification (bank details, tax registration) and DNS/domain cutover are calendar time, not engineering time. They can run alongside Weeks 1–4 without adding to the 9-week total — but only if someone kicks them off on day one.
=======
| Equivalent duration, single engineer alone | ~94 working days (~19 weeks) |

The nine weekly totals run 14 / 10 / 10 / 11.5 / 10 / 11 / 10 / 9 / 8 person-days — Week 1 (environment stand-up) and Week 6 (the 1 GB file-management pipeline) are the two genuine overflow weeks; Weeks 8–9 run under capacity by design, absorbing that overflow as launch-hardening buffer rather than schedule risk. None of the per-week figures assume overtime — they're presented as-is so a slipping week is visible immediately rather than smoothed away.

**Not counted above:** Stripe account/business verification lead time (bank details, tax registration) and DNS/domain cutover are calendar-time, not engineering-time, and can run in parallel with Weeks 1–4 without adding to the 9-week figure — but only if kicked off on day one.
>>>>>>> f01f3a13ac42a94bee41d61e14a3cd2e42fa4e32

---

*Source: BRD-product-and-checkout.md v3.0 (2026-07-28). Requirement IDs and acceptance criteria are unchanged from the BRD; sizing, sequencing, and the INFRA/API/V-verify supporting tasks are this plan's addition.*
