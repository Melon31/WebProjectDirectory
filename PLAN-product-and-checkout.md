# Engineering Plan — Digital Product Store

**Derived from:** BRD-product-and-checkout.md v1.4 (final baseline)
**Audience:** Architect (design decisions, TRD, verifications) and Implementer (build order, tasks)
**Date:** 2026-07-23
**Status:** Draft plan for TRD elaboration

> This plan translates the BRD's *what/why* into an engineering *how-to-sequence*. It is organized around **workstreams (WS)** with explicit dependencies, a **critical path**, and a mapping from every requirement to the workstream that delivers it. It does **not** fix framework/schema/hosting choices — those are the architect's TRD deliverables, called out in §7.

---

## 1. Summary of the system

A single-operator store selling digital products (≤1 GB each), guest checkout only, paid via **Stripe embedded Payment Element** with **Stripe Tax**. Five public/operator surfaces:

| Surface | Requirements | Notes |
|---|---|---|
| Product Page | PP-01…09 | Image window 1024×1024 fill-crop, Impact title, Purchase→Checkout |
| Checkout Page | CO-01…06, PAY-01…07 | Line items, subtotal, Stripe-Tax total, email, green Pay |
| Confirmation Page | CONF-01…02, DEL-01 | Download link + receipt number; delivery point |
| Recovery Page | DEL-04…07 | Email + receipt number → re-issue link, rate-limited, non-enumerable |
| Admin Interface | ADMIN-01…08 | Catalog, files, images, tax mapping, transaction visibility |

Backend responsibilities that cut across surfaces: **catalog domain**, **file storage + archive pipeline**, **tokenized download service**, **payment/order lifecycle**, **entitlement/retention enforcement**, and **security/abuse controls**.

---

## 2. Architecture — runtime components

```mermaid
graph TD
    subgraph Client["Client (responsive, Chromium-primary)"]
        PPui[Product Page UI]
        COui[Checkout Page UI + Stripe.js Payment Element]
        CONFui[Confirmation Page UI]
        RECui[Recovery Page UI]
        ADMui[Admin UI + rich-text editor]
    end

    subgraph App["Application / API layer (HTTPS)"]
        Catalog[Catalog service<br/>products, types, images]
        TaxMap[Tax-code mapping service<br/>type → Stripe tax code]
        PayApi[Payment API<br/>PaymentIntent, Stripe Tax]
        Webhook[Stripe webhook handler<br/>server-side confirmation]
        OrderSvc[Order service<br/>txn + receipt number]
        DownloadSvc[Download token service<br/>issue/validate, range, attachment]
        ArchiveSvc[Archive builder<br/>ZIP cache on publish/change]
        RecoverySvc[Recovery service<br/>match + rate-limit + non-enum]
        AdminAuth[Admin auth / RBAC]
        Audit[Audit + delivery-failure log]
    end

    subgraph Data["Storage"]
        DB[(Relational DB<br/>products, types, tax map,<br/>orders, tokens, audit)]
        Blob[(Object storage<br/>source files, cached ZIPs, images)]
    end

    subgraph Ext["External"]
        Stripe[(Stripe: Payment Element,<br/>Stripe Tax, receipts, webhooks)]
    end

    PPui --> Catalog
    COui --> PayApi
    COui --> Stripe
    PayApi --> TaxMap
    PayApi --> Stripe
    Stripe -- webhook --> Webhook
    Webhook --> OrderSvc
    OrderSvc --> DownloadSvc
    CONFui --> OrderSvc
    CONFui --> DownloadSvc
    RECui --> RecoverySvc
    RecoverySvc --> OrderSvc
    RecoverySvc --> DownloadSvc
    DownloadSvc --> Blob
    ArchiveSvc --> Blob
    ADMui --> AdminAuth
    ADMui --> Catalog
    ADMui --> ArchiveSvc
    ADMui --> TaxMap
    ADMui --> OrderSvc
    Catalog --> DB
    TaxMap --> DB
    OrderSvc --> DB
    DownloadSvc --> DB
    RecoverySvc --> DB
    Audit --> DB
    Catalog --> Blob
```

**Key architectural invariants (from the BRD, non-negotiable):**

- **INV-1** — A download token is issued **only after server-side payment confirmation** (PAY-03, DEL-02). Client redirect never grants access.
- **INV-2** — All product bytes are served **behind a valid token**, never at a guessable/enumerable URL, and **always with `Content-Disposition: attachment`** (DEL-02, DEL-09f, V-03).
- **INV-3** — Purchased content must remain retrievable for the **full 12-month recovery window**, even after withdrawal/unavailability (DEL-10c). Retention is decoupled from catalog availability.
- **INV-4** — No sale proceeds **untaxed by accident**: a product cannot be published without a product type mapping to a valid Stripe tax code (PAY-07c, ADMIN-08).
- **INV-5** — The **Stripe receipt number** is captured and stored against every transaction and is the sole recovery reference (DEL-06).

---

## 3. Workstreams and their dependencies

Ten workstreams. The dependency graph below drives sequencing; the critical path is highlighted in §5.

```mermaid
graph LR
    WS0["WS0 Foundations<br/>infra, HTTPS, CI,<br/>DB+storage, Stripe acct"]
    WS1["WS1 Catalog domain<br/>data model, product types,<br/>tax-map config"]
    WS2["WS2 Admin interface<br/>CRUD, auth, rich-text,<br/>availability, tax mapping UI"]
    WS3["WS3 File + delivery pipeline<br/>upload, ZIP cache,<br/>token service, range+attachment"]
    WS4["WS4 Product Page"]
    WS5["WS5 Checkout + Payment<br/>Payment Element, Stripe Tax"]
    WS6["WS6 Order + Confirmation<br/>webhook, receipt capture"]
    WS7["WS7 Delivery + Recovery<br/>link on confirm, recovery page"]
    WS8["WS8 Retention + entitlements<br/>safeguards, disclosure"]
    WS9["WS9 Security + abuse + observability"]

    WS0 --> WS1
    WS0 --> WS3
    WS0 --> WS5
    WS1 --> WS2
    WS1 --> WS4
    WS1 --> WS5
    WS3 --> WS2
    WS3 --> WS7
    WS2 --> WS4
    WS5 --> WS6
    WS6 --> WS7
    WS1 --> WS6
    WS6 --> WS8
    WS3 --> WS8
    WS2 --> WS8
    WS9 -.cross-cutting.-> WS3
    WS9 -.cross-cutting.-> WS5
    WS9 -.cross-cutting.-> WS7
    WS9 -.cross-cutting.-> WS2
```

### WS0 — Foundations *(architect-led)*
Provision environment, HTTPS everywhere (GEN-09, PAY-05), DB + object storage, CI/CD, secrets. Configure the **Stripe account**: USD, cards, **Stripe Tax enabled**, **automatic receipt emails** (PAY-06, CONF-02). Establish app skeleton and routing for the five surfaces.
**Delivers:** GEN-07, GEN-08 (baseline), GEN-09 (baseline), PAY-06.
**Blocks:** everything.

### WS1 — Catalog domain & tax-code configuration
Data model for products (GEN-02): title, vendor, price(USD), product type, description(rich), images[], availability, files[]. **Product-type registry** and **type→Stripe-tax-code mapping as editable configuration** (PAY-07b). Enforce **INV-4** at the domain level (publish guard / default type — PAY-07c).
**Delivers:** GEN-02, GEN-03, GEN-05 (data), PAY-07 (a/b/c domain rules).
**Depends on:** WS0. **Verification:** **V-02** (validate mapping against live Stripe tax codes).

### WS2 — Administrative interface
Operator auth separate from customer flow (ADMIN-04). Product CRUD (ADMIN-01), rich-text editor (ADMIN-02), availability toggle (ADMIN-03), image upload/reorder (ADMIN-06), **product-type + tax-mapping UI with publish block on unmapped** (ADMIN-08), read-only transaction + recovery views (ADMIN-07). File management UI is ADMIN-05 but its engine lives in WS3.
**Delivers:** ADMIN-01…08.
**Depends on:** WS1 (domain), WS3 (file engine for ADMIN-05), later hooks into WS6/WS8 for transaction visibility & delete safeguards.

### WS3 — File management & delivery pipeline *(highest technical risk)*
Object storage layout (non-enumerable). **Resumable/chunked upload** with progress and **1 GB cumulative cap** enforcement (ADMIN-05a/b/c). **Archive builder**: ZIP, folder-named-after-product, preserve structure, **cache on publish/change**, regenerate on file change (DEL-09a/b/e, ADMIN-05d). Delivery-format indicator bare-file vs archive (DEL-09f, ADMIN-05e). **Download token service**: unguessable tokens, 30-day validity, unlimited downloads, bound to one transaction's product (DEL-02, DEL-03). **HTTP range/resumable serving**, timeouts sized for 1 GB, **no mid-transfer expiry** (DEL-08). **`Content-Disposition: attachment` always** (DEL-02, DEL-09f).
**Delivers:** ADMIN-05, DEL-02, DEL-08, DEL-09.
**Depends on:** WS0. **Verification:** **V-03** (attachment disposition across Chromium + file types).

### WS4 — Product Page
1024×1024 fill-crop main window scaling to 1:1 on mobile (PP-02, GEN-08). Thumbnail strip (PP-03). Impact web font embedded, Arial fallback (PP-04). Vendor/price styling (PP-05, PP-06). Purchase button → Checkout, buy-1, availability-aware disable + notice (PP-07, GEN-05). **Sanitized** rich-text render (PP-08, GEN-09). Two-region reflow layout (PP-09). Include DEL-10b version-policy disclosure at point of purchase.
**Delivers:** PP-01…09, DEL-10b (partial).
**Depends on:** WS1 (product read API), WS2 (content to display).

### WS5 — Checkout & Payment
Checkout page: line items (CO-04), subtotal (CO-02), **Stripe-Tax total** (CO-03), email collection with validation + recovery advisory (CO-06), embedded **Payment Element** (PAY-02), green Pay (CO-05). Create PaymentIntent with automatic tax using type-derived code (PAY-07a) and collected location (PAY-06). Decline/error/cancel handling (PAY-04). PCI-minimal via Payment Element (PAY-05).
**Delivers:** CO-01…06, PAY-01…05, PAY-07a.
**Depends on:** WS0 (Stripe), WS1 (product + tax code).

### WS6 — Order lifecycle & Confirmation
**Stripe webhook handler** = source of truth for success (PAY-03, INV-1). On confirmed payment, create order record and **capture + store the Stripe receipt number** (DEL-06a, INV-5). Confirmation page (CONF-01 a–d): download link, receipt number (clearly labeled), recovery guidance/link, version-policy restatement. Handle **V-01** — receipt number may not be populated at first render (show-when-available, never blank/placeholder). Stripe email receipt is dashboard-configured (CONF-02).
**Delivers:** CONF-01…02, DEL-06a/b, PAY-03 (server confirmation).
**Depends on:** WS5. **Verification:** **V-01**.

### WS7 — Delivery on confirmation & Recovery page
Confirmation page presents the **single tokenized link** with filename/type/size (DEL-01), issued only post-confirmation (INV-1). **Recovery page**: email + receipt number match → re-issue link to **current version** within 12 months (DEL-04, DEL-06, DEL-10a). **Abuse/privacy**: rate-limit per IP + email, escalating delay/challenge, **non-enumeration** generic responses, log attempts, match on **both** values (DEL-07 a–d). Delivery-failure handling with support + recovery routes and logging (DEL-05). Expired-link and failure messages link to recovery (DEL-03, DEL-04a).
**Delivers:** DEL-01, DEL-03 (customer-facing), DEL-04, DEL-05, DEL-06c, DEL-07.
**Depends on:** WS3 (tokens/serving), WS6 (orders/receipt numbers).

### WS8 — Retention & entitlement safeguards
Retention model decoupling **purchased-content availability** from **catalog availability** (INV-3, DEL-10c). Unavailable/withdrawn products keep serving outstanding entitlements without invalidating issued links (GEN-05, ADMIN-03). **Operator safeguard**: warn + require explicit confirmation on delete/replace that would orphan an in-window entitlement (DEL-10d, ADMIN-01). Version-policy disclosure surfaced on Product/Checkout/Confirmation (DEL-10b).
**Delivers:** DEL-10 (a–d), reinforces GEN-05, ADMIN-01, ADMIN-03, ADMIN-05.
**Depends on:** WS6 (entitlement records), WS3 (retained content), WS2 (safeguard UI).

### WS9 — Security, abuse protection & observability *(cross-cutting)*
HTTPS enforcement (GEN-09, PAY-05), rich-text sanitization pipeline (PP-08, ADMIN-02), token unguessability + storage-access-only-via-token (DEL-02, ADMIN-05f), recovery abuse controls (DEL-07), audit/delivery-failure logging visible to operator (DEL-05, DEL-07c, ADMIN-07). Runs alongside WS2/3/5/7; not a gate but a required exit criterion for each.

---

## 4. Requirement → workstream traceability

| Workstream | Requirements delivered |
|---|---|
| WS0 | GEN-07, GEN-08*, GEN-09*, PAY-06 |
| WS1 | GEN-02, GEN-03, GEN-05*, PAY-07(a/b/c) |
| WS2 | ADMIN-01, ADMIN-02, ADMIN-03, ADMIN-04, ADMIN-06, ADMIN-07, ADMIN-08 |
| WS3 | ADMIN-05, DEL-02, DEL-08, DEL-09 |
| WS4 | PP-01…PP-09, DEL-10b* |
| WS5 | CO-01…CO-06, PAY-01…PAY-05, PAY-07a |
| WS6 | CONF-01, CONF-02, PAY-03, DEL-06(a/b) |
| WS7 | DEL-01, DEL-03, DEL-04, DEL-05, DEL-06c, DEL-07 |
| WS8 | DEL-10(a/b/c/d), GEN-05*, ADMIN-01*, ADMIN-03* |
| WS9 | GEN-09, PP-08*, DEL-02*, DEL-07*, ADMIN-07* |

\* = shared/reinforced across workstreams. Every one of the 52 requirements maps to at least one owning workstream.

---

## 5. Build sequence & critical path

```mermaid
graph LR
    P0["Phase 0<br/>WS0 Foundations + Stripe acct"]
    P1["Phase 1<br/>WS1 Catalog + WS3 pipeline (parallel)"]
    P2["Phase 2<br/>WS2 Admin"]
    P3["Phase 3<br/>WS4 Product + WS5 Checkout (parallel)"]
    P4["Phase 4<br/>WS6 Order/Confirmation"]
    P5["Phase 5<br/>WS7 Delivery + Recovery"]
    P6["Phase 6<br/>WS8 Retention + WS9 hardening + V-01/02/03"]
    P0 --> P1 --> P2 --> P3 --> P4 --> P5 --> P6
```

**Critical path:** `WS0 → WS3 → WS7` (the delivery pipeline and tokenized/resumable/attachment serving are the riskiest and gate the whole post-purchase experience) intersecting with `WS0 → WS1 → WS5 → WS6 → WS7`. WS7 cannot complete until **both** the pipeline (WS3) and the order/receipt lifecycle (WS6) are done.

**Parallelization opportunities:**
- WS1 and WS3 run in parallel after WS0 (different concerns: domain vs. storage).
- WS4 and WS5 run in parallel after WS1/WS2 (presentation vs. payment).
- WS9 runs continuously as an exit gate on WS2/3/5/7.

**Earliest integration demo (thin vertical slice):** publish one product (WS1+WS2 minimal) → view it (WS4) → pay (WS5) → confirm + receipt captured (WS6) → download bare file with attachment header (WS3+WS7). Stand this up before broadening to multi-file/archive, recovery, and retention.

---

## 6. Design-time verifications (own before coding the dependent path)

| # | Verification | Owner | Blocks | When |
|---|---|---|---|---|
| **V-01** | When does Stripe populate the **receipt number** relative to payment confirmation? Handle not-yet-available at first Confirmation render (show-when-available, no blank/placeholder). | Architect | WS6, WS7 recovery | Before WS6 confirmation UI |
| **V-02** | Validate **product-type → Stripe tax code** mapping against current Stripe Tax codes; confirm no-valid-mapping safeguard behavior. | Architect | WS1 publish guard, WS5 tax | Before WS1 mapping finalized |
| **V-03** | Confirm **`Content-Disposition: attachment`** behaves across Chromium browsers for all sellable file types (bare single-file case). | Architect + Impl | WS3 serving | During WS3, before WS7 go-live |

These are the three explicit unknowns the BRD hands to design (§12). Treat each as a spike with a written finding in the TRD before its dependent workstream is coded.

---

## 7. Architect deliverables (TRD scope, not decided here)

The BRD defers these to the TRD; the architect must decide and document:

- Framework(s), language, rendering model for the five surfaces.
- **Data schema**: products, images, product_types, tax_code_map, files, orders, download_tokens, recovery_attempts, audit_log, entitlements.
- **Object storage provider + CDN**, layout guaranteeing non-enumerability, range support, and 1 GB timeouts (DEL-08b).
- **Archive strategy**: build/cache location, invalidation trigger, streaming vs. materialized ZIP (DEL-09e).
- **Token scheme**: signing/opaque, expiry enforcement, mid-transfer safety (DEL-03, DEL-08c).
- **Stripe integration mode**: PaymentIntent + automatic tax, webhook vs. server-side retrieval for INV-1 (PAY-03).
- **Rich-text**: editor + sanitization allow-list (PP-08, ADMIN-02, GEN-09).
- **Rate-limiting / anti-enumeration** approach for recovery (DEL-07).
- **Retention/entitlement model** enforcing INV-3 across delete/withdraw (DEL-10).
- **Admin authN/authZ** mechanism (ADMIN-04).

## 8. Implementer task hooks (per workstream)

Each workstream becomes an epic; tickets carry the requirement IDs above as acceptance criteria. Suggested Definition-of-Done per surface/service:
- Requirement IDs cited in the ticket are demonstrably satisfied.
- WS9 exit gate passed (HTTPS, sanitization/token/abuse controls where applicable).
- Traceable QA case exists (the BRD notes QA references requirement IDs directly).
- For WS3/WS6/WS7: the four invariants INV-1…INV-5 are asserted by automated tests.

---

## 9. Top risks

| Risk | Requirement | Mitigation |
|---|---|---|
| Bare browser-renderable file executes in-origin | DEL-02, DEL-09f | INV-2 attachment header + V-03 verification; serve from isolated storage origin |
| Client redirect grants download without paid confirmation | PAY-03, DEL-02 | INV-1 server-side webhook gate; tokens never minted client-side |
| Receipt number missing at confirmation render → broken recovery | DEL-06c | V-01 spike; show-when-available UX |
| Product published untaxed | PAY-07c | INV-4 publish guard / default type; V-02 |
| Deleting product orphans in-window entitlements | DEL-10c/d | INV-3 retention decoupling + ADMIN-01 confirm-and-warn safeguard |
| 1 GB download fails near end, no per-file recovery | DEL-08 | Resumable range serving, sized timeouts, no mid-transfer expiry |
| Recovery page enumeration / abuse | DEL-07 | Rate-limit + generic responses + both-value match |
```
