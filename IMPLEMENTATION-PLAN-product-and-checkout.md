# Implementation Plan — Digital Product Store

**Derived from:** BRD-product-and-checkout.md v3.0 (2026-07-28)
**Audience:** Architect + Implementer (2-engineer delivery team), Lead (git approval)
**Status:** Proposed build sequence — 9 weekly deliveries

> This plan sequences all 51 BRD requirements into an acyclic dependency graph, split into nine 1-week deliveries for a team of exactly two engineers, built under test-driven development (red phase → green phase per week). It supersedes nothing in `PLAN-product-and-checkout.md` (an earlier workstream-based draft against BRD v1.4) — it's a delivery-scheduling view against the current v3.0 baseline, with T-shirt sizing and calendar estimates the earlier draft didn't carry.

---

## 1. Method & assumptions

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

## 6. Time estimate

| Metric | Value |
|---|---|
| Total effort (both engineers, red + green combined) | 93.5 person-days |
| Average effort per engineer | ~46.75 person-days |
| Calendar duration, 2 engineers in parallel | 9 weeks (45 working days) |
| Equivalent duration, single engineer alone | ~94 working days (~19 weeks) |

The nine weekly totals run 14 / 10 / 10 / 11.5 / 10 / 11 / 10 / 9 / 8 person-days — Week 1 (environment stand-up) and Week 6 (the 1 GB file-management pipeline) are the two genuine overflow weeks; Weeks 8–9 run under capacity by design, absorbing that overflow as launch-hardening buffer rather than schedule risk. None of the per-week figures assume overtime — they're presented as-is so a slipping week is visible immediately rather than smoothed away.

**Not counted above:** Stripe account/business verification lead time (bank details, tax registration) and DNS/domain cutover are calendar-time, not engineering-time, and can run in parallel with Weeks 1–4 without adding to the 9-week figure — but only if kicked off on day one.

---

*Source: BRD-product-and-checkout.md v3.0 (2026-07-28). Requirement IDs and acceptance criteria are unchanged from the BRD; sizing, sequencing, and the INFRA/API/V-verify supporting tasks are this plan's addition.*
