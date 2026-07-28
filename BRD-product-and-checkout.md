# Business Requirements Document (BRD)
## E-Commerce – Digital Product Store

## 1. Document Control

| | |
|---|---|
| **Document version** | 3.0 (Restructured for three-role delivery team) |
| **Date** | July 28, 2026 |
| **Prepared for** | Delivery Team — Architect, Implementer, and Lead |
| **Status** | **Baseline. All business questions (Q-01 to Q-16, R-01 to R-12) are resolved; no open items remain.** Three technical points require verification during design and are carried inside the relevant requirements — see Section 9. |
| **Supersedes** | v2.0 |

---

## 2. Executive Summary

The client is a single-operator business that wants to sell digital products (e-books, software, audio, video, and similar downloadable goods) directly to consumers online. The engagement covers five pieces: a **Product Page**, a **Checkout Page** with embedded Stripe payment, a **Confirmation Page** with an emailed Stripe receipt, a **digital delivery and self-service recovery** mechanism, and an **Administrative Interface** for the operator to manage the catalog.

The release deliberately excludes a multi-item cart, customer accounts, shipping, and stock-quantity tracking — the business is a single-product-at-a-time, guest-checkout, digital-only storefront. Every requirement in Section 8 carries an explicit, testable acceptance criterion so QA can verify the build against the business intent without reinterpreting prose.

Delivery is carried out by a three-role team rather than a single contractor: an **Architect** who controls and designs the implementation, an **Implementer** who writes the code and deploys it to production, and a **Lead** who is consulted only when the Architect, Product Owner, and Implementer cannot resolve a question among themselves, and who controls all git submissions. See Section 5 for the full role breakdown and escalation path.

## 3. Business Objectives

| # | Objective | Supporting requirements |
|---|---|---|
| BO-1 | Let a customer discover, evaluate, and purchase a single digital product with minimal friction (no account creation, no cart). | PP-01–PP-09, CO-01–CO-06, GEN-06 |
| BO-2 | Process payment securely with minimal PCI burden on the operator, using Stripe as the sole processor. | PAY-01–PAY-06 |
| BO-3 | Apply the correct sales tax automatically, without per-sale operator effort, and keep tax-code mappings maintainable as the catalog grows. | PAY-07, ADMIN-08 |
| BO-4 | Deliver the purchased digital content reliably and safely, immediately and later, without requiring a customer account. | CONF-01, CONF-02, DEL-01–DEL-10 |
| BO-5 | Give the operator a single interface to manage products, files, images, availability, and tax mappings without needing developer involvement for routine changes. | ADMIN-01–ADMIN-08 |
| BO-6 | Guarantee that a paying customer's access to what they bought survives operator-side catalog changes (price edits, unavailability, deletion, content updates) for a defined window. | GEN-05, DEL-10 |

## 4. Scope

**In scope for this release**

- The **Product Page** (Section 8.2)
- The **Checkout Page**, including **Stripe** payment via the embedded Payment Element (Section 8.3)
- The **Confirmation Page** and **Stripe email receipt** (Section 8.4)
- **Digital product delivery** and a **self-service download recovery page** (Section 8.5)
- The **Administrative Interface** for managing products, files, and tax categories (Section 8.6)

**Explicitly out of scope for this release**

- A multi-item **shopping cart** (noted as a future consideration by the client)
- **Customer accounts** (registration, login, order history) — guest checkout only
- **Shipping / physical fulfillment** — products are digital
- **Stock/inventory quantity tracking** — not applicable to digital goods (an availability toggle is still required; see GEN-05)
- **Downloading individual files out of a multi-file product** — such products are delivered as one archive (see DEL-09)
- **Retention of superseded product versions** — customers always receive the current version (see DEL-10)
- Returns and refunds workflows

## 5. Team Structure & Stakeholders

The single "software development contractor" of prior versions is split into three delivery roles for this engagement:

| Role | Responsibility |
|---|---|
| **Architect** | Controls and designs the implementation process: translates this BRD into the Technical Requirements Document (TRD), makes the technical design decisions the requirements depend on (including the design-time verifications in Section 9), and directs how the Implementer builds the system. |
| **Implementer** | Writes the code and interacts with the production environment to deploy it, building to the Architect's design and to this BRD's requirements and acceptance criteria (Section 8). |
| **Lead** | Consulted only when a question cannot be resolved among the Architect, Product Owner, and Implementer, and acts as final decision-maker on such escalations. Controls all git submissions — no commit, merge, or release proceeds without the Lead's approval, regardless of who authored it. |

**Escalation path.** The Architect and Implementer resolve implementation questions directly with each other; business-facing questions go to the Product Owner. A question reaches the Lead only when the Architect, Product Owner, and Implementer cannot agree among themselves. Independent of escalation, every git submission requires the Lead's sign-off before it merges or ships.

**Other stakeholders**

| Stakeholder | Interest |
|---|---|
| Product owner (client) | Owns business decisions recorded in Section 8.1 and Section 9; approves scope changes. |
| QA / testing function | Uses the acceptance criteria in Section 8 as the source of test cases, mapped to requirement IDs. |

## 6. Definitions / Glossary

| Term | Meaning in this document |
|---|---|
| **Product** | A single digital item offered for sale: title, vendor name, price, product type, description, image(s), availability status, and **one or more downloadable files totalling no more than 1 GB**. |
| **Vendor** | The **brand/source label** shown for a product. This is a single-operator store, so "vendor" is display metadata only — not an independent seller with payouts. |
| **Instance** | One unit of a product. Purchases are fixed at one instance. |
| **Product type** | A classification recorded against each product (e.g., e-book, software, audio, video) that drives automatic tax-code selection. See PAY-07. |
| **Deliverable** | What the customer actually downloads: the **bare file** if the product has exactly one file, or a **single archive** if it has two or more. See DEL-09. |
| **Subtotal** | Price of the product(s) **before** tax. |
| **Total** | Final amount payable, **including** tax (computed by Stripe Tax). |
| **Availability status** | A per-product flag marking it available or unavailable for purchase (no quantity tracking). |
| **Stripe Payment Element** | Stripe's embedded UI component that renders card fields directly on our Checkout Page. |
| **Stripe Tax** | Stripe's service that calculates the correct tax for a transaction based on the customer's location and the product's tax code. |
| **Download link** | A tokenized URL, generated after confirmed payment, through which the customer retrieves the deliverable. |
| **Recovery page** | A public page where a customer who has lost their Confirmation Page can re-obtain their download link. See DEL-04. |
| **Transaction reference** | The **Stripe receipt number**, which the customer quotes to prove which purchase is theirs when using the recovery page. See DEL-06. |
| **Recovery window** | The 12 months from purchase during which a customer may re-obtain their download. See DEL-03. |

## 7. Assumptions & Constraints

- Stripe is the sole payment processor and sole source of tax calculation and email receipts; no alternate processor is in scope.
- The store is single-operator; Stripe Connect and any multi-vendor payout mechanism are explicitly out of scope (GEN-03).
- Guest checkout only — no authentication system is built for customers; the recovery page (DEL-04) is the sole post-purchase self-service path.
- All pricing and settlement are in USD; multi-currency is not supported this release (GEN-07).
- Primary browser target is Chromium-based; other modern browsers are best-effort, not guaranteed (GEN-08).
- A single product's files are capped at 1 GB combined; this bounds the delivery, upload, and archive-generation design (DEL-08, DEL-09, ADMIN-05).
- The Impact typeface must be legally embeddable/licensable for web use; Arial is the contractual fallback (PP-04).
- Three technical points are unresolved pending design-time verification, not business decisions — see Section 10 (V-01 to V-03).

## 8. Business Requirements

Every functional requirement has a **unique, human-readable identifier** (for example, `PP-02`) so it can be referenced directly from the TRD and from QA test cases. **Identifiers are stable across versions and are never renumbered.** A full index appears in Section 11. Each requirement is followed by its **Acceptance Criteria** — the testable, pass/fail conditions QA uses to confirm the requirement has been met.

### 8.1 Confirmed Decisions (quick reference)

Detailed requirements below reflect these settled parameters.

| Topic | Decision |
|---|---|
| Purchase flow | Single product; **Purchase goes straight to Checkout**. A cart may be added in future. |
| Operator model | **Single-operator** store; vendor = brand label only (no marketplace, no Stripe Connect). |
| Product type | **Digital** goods (no shipping/address). |
| Currency & payment | **USD** (e.g., `$4.99`); **credit/debit cards** via Stripe. |
| Tax calculation | Calculated with **Stripe Tax**. |
| Tax codes | **Automatically applied** per product, based on the product's recorded **product type**. |
| Image fit | **Fill and crop** within the fixed **1024x1024** window; do not resize/reshape the window. |
| Product management | Via an **administrative interface**, **built as part of this engagement**. |
| Availability | No stock tracking; product can be marked **unavailable** → notify customer and block purchase until available. |
| Checkout access | **Guest checkout** only (no accounts). |
| Responsiveness/browsers | **Responsive** for accessibility; primary target **Chromium-based** browsers. |
| Post-purchase | **Confirmation page** + **Stripe email receipt**. |
| Digital delivery | **A single download link on the Confirmation Page.** |
| Download packaging | **Single-file product → the bare file.** **Multi-file product → one archive** containing all its files. No downloading individual files out of a multi-file product. |
| Download recovery | **Self-service recovery page** — customer supplies email + **Stripe receipt number**. |
| Product size cap | **1 GB total per product**, whether the product is one file or many. |
| File types | **Any file type** supported. |
| Link validity | Download links valid **30 days** from purchase, unlimited downloads; recovery available for **12 months** from purchase. |
| Version policy | **Latest version only.** Superseded versions are not retained; a returning customer receives the product as it currently stands. |
| Title font | **Impact**, embedded/licensed; fallback **Arial**. |
| Quantity | **Fixed at 1** per purchase. |
| Description | **Advanced/rich formatting** supported. |
| Checkout summary | Show **line items**: product, quantity (always 1), price. |
| Stripe integration | **Embedded Stripe Payment Element**. |

### 8.2 Product Page Requirements (PP)

The Product Page is the primary page for a product the customer is interested in.

**PP-01 – Purpose.**
The Product Page presents a single product's images, identifying information (title, vendor, price), a purchase action, and the vendor's description.

*Acceptance criteria*
- Loading a product's URL renders images, title, vendor name, price, a Purchase action, and the description simultaneously on one page, with no additional navigation required.

**PP-02 – Main image window (fill and crop).**
The page must include a main image window measuring **1024 x 1024 pixels** that displays the currently selected product image. Images **fill** the window and are **cropped** as needed to fit; the window itself is **not** resized or reshaped to accommodate differing image dimensions. On smaller viewports the window scales proportionally while retaining its 1:1 square aspect ratio (per GEN-08).

*Acceptance criteria*
- The main image container measures 1024×1024 px at desktop widths.
- An uploaded image with a non-square aspect ratio (e.g., 1920×1080) fills the window edge-to-edge with cropping, and the window itself does not stretch, shrink, or change shape.
- At a 375 px viewport width, the window scales down but remains square (measured width equals measured height).

**PP-03 – Additional images (thumbnail strip).**
When a product has **more than one** vendor-supplied image, a row of **miniature image windows (thumbnails)** must be displayed **directly beneath** the main image window. **Selecting a thumbnail displays that image in the main image window.** When a product has exactly one image, **no thumbnails are shown.** (Thumbnail size and any selected-state highlight are design details to be agreed.)

*Acceptance criteria*
- A product with 3 images renders exactly 3 thumbnails beneath the main window.
- Clicking/tapping any thumbnail swaps the main window to display that image, without a page reload.
- A product with exactly 1 image renders zero thumbnails.

**PP-04 – Product title (Impact, embedded; Arial fallback).**
The product **title** is displayed to the **upper-right** of the main image window, in a **large, bold** style using the **Impact** typeface. Impact must be **embedded/licensed** as a web font, with **Arial** as the defined fallback.

*Acceptance criteria*
- The title renders in the Impact typeface when the web font loads successfully.
- Blocking the Impact font file (via dev-tools network throttling/blocking) causes the title to visibly fall back to Arial rather than a generic serif/sans-serif default.
- At desktop widths, the title is positioned upper-right of the main image window.

**PP-05 – Vendor name.**
The **vendor's name** is displayed **directly beneath the title**, in a **light gray** color and a visually lighter treatment than the title. It is a brand/source label only (per GEN-03).

*Acceptance criteria*
- Vendor name appears immediately below the title, in a light-gray color value, with a lighter font weight than the title.

**PP-06 – Price.**
The product **price** is displayed **beneath the vendor name**, in a **large, bold** style consistent with the title but at a **smaller size than the title**, formatted as USD (e.g., `$4.99`).

*Acceptance criteria*
- Price appears beneath the vendor name, bold, at a font size smaller than the title's.
- Price is formatted as `$X.XX` and matches the value stored in the product record exactly (no rounding drift).

**PP-07 – Purchase button (buy 1, straight to checkout, availability-aware).**
A **"Purchase" button** is displayed **beneath the price**, with **clear vertical spacing** separating it from the price above and the description below. Activating it purchases exactly **one (1) instance** of the product and takes the customer **directly to the Checkout Page** for that product (no cart). Quantity is **fixed at one**; there is no quantity selector. When the product is **unavailable** (GEN-05), the button is disabled, a notification is shown, and purchase is prevented until availability is restored.

*Acceptance criteria*
- Clicking Purchase on an available product navigates directly to the Checkout Page pre-loaded with quantity 1 of that product — no intermediate cart screen is shown.
- No quantity selector/stepper exists anywhere on the page.
- When the product's availability is set to unavailable, the Purchase button is disabled (not clickable) and a visible notification is shown in its place.
- Restoring availability re-enables the button without requiring any other change to the product.

**PP-08 – Product description (advanced formatting).**
The **vendor's description** is displayed **beneath the Purchase button** and must support **advanced/rich formatting** (e.g., headings, bold/italic, lists, links, line breaks, and images). Stored rich content must be **sanitized on render** to prevent script injection (see GEN-09). The exact allowed feature set and the authoring editor are design/TRD details; a standard rich-text feature set is a reasonable default.

*Acceptance criteria*
- A description authored with headings, bold/italic text, a list, a link, line breaks, and an embedded image renders with matching formatting on the Product Page.
- A description containing an injected `<script>` tag or an `onerror=` attribute does not execute when the page renders (verified by attempting a stored-XSS payload and confirming no script execution).

**PP-09 – Page layout.**
The page uses a two-region layout: the **image area** (main window plus any thumbnails) on the **left**, and the **product information** (title, vendor name, price, Purchase button) positioned to the **upper-right** of the image window, with the **description below**. On narrow screens the layout reflows to a single column (per GEN-08).

*Acceptance criteria*
- At desktop widths, the image area is positioned left of the product information block, with the description below both.
- At a narrow viewport (e.g., below 600 px), the layout reflows to a single column with no overlapping elements and no horizontal scrolling.

### 8.3 Checkout Page & Payment Requirements (CO / PAY)

The Checkout Page displays, in reading order: the line items (CO-04), the subtotal (CO-02), the total (CO-03), the customer email and embedded card fields, and the green Pay button (CO-05).

**CO-01 – Purpose.**
The Checkout Page lets the customer **review the cost** of the purchase and **pay to complete it**.

*Acceptance criteria*
- The Checkout Page simultaneously displays a cost breakdown and a payment action for the specific product carried over from the Product Page.

**CO-02 – Subtotal display.**
The page must display the **subtotal** — the price of the product(s) **before tax**.

*Acceptance criteria*
- The displayed subtotal equals the product's configured price and excludes any tax amount.

**CO-03 – Total display (Stripe Tax).**
**Beneath the subtotal**, the page must display the **final total, inclusive of tax**. Tax is calculated using **Stripe Tax**, using the customer's location and the tax code automatically derived from the product's type (PAY-07). The necessary location/billing details are collected during checkout (see PAY-06).

*Acceptance criteria*
- For a billing address in a taxable jurisdiction, the displayed Total equals Subtotal plus the tax amount computed by Stripe Tax, and is positioned beneath the Subtotal.
- Entering a billing address in a different jurisdiction before payment submission updates the computed tax and Total accordingly.

**CO-04 – Order summary / line items.**
The page must display a **list of the product(s) to be purchased**, each showing the **product**, its **quantity** (always 1 in this release), and its **price**. This list appears above the subtotal.

*Acceptance criteria*
- The line-item list shows the product name, quantity "1", and unit price, positioned above the subtotal.

**CO-05 – Pay button (green, embedded Stripe).**
A **green "Pay" button** is displayed **beneath the total**. Card-entry fields are embedded on the Checkout Page via Stripe's Payment Element; activating the button submits the payment through Stripe (see PAY-02). On success the customer proceeds to the Confirmation Page (CONF-01).

*Acceptance criteria*
- The Pay button renders in green, positioned beneath the Total.
- Card fields are Stripe Payment Element components embedded in the page (verifiable via DOM/iframe inspection), not custom-built input fields.
- Submitting valid test-card details via the Pay button and succeeding redirects the customer to the Confirmation Page.

**CO-06 – Email address collection.**
The Checkout Page must collect a **customer email address**, which is passed to Stripe so the receipt is issued (see CONF-02, PAY-06). The field must be validated for format before payment is submitted. The customer must be made aware that this address is where their receipt is sent and that it is required, together with the receipt number, to recover their download later (DEL-06).

*Acceptance criteria*
- Submitting an invalid email format (e.g., `abc`) blocks payment submission and shows a validation message.
- A valid email entered at checkout is attached to the resulting Stripe PaymentIntent/Customer object (verifiable in the Stripe Dashboard for a test transaction).
- The page displays copy explaining the email is used for the receipt and is required, along with the receipt number, for later recovery.

**PAY-01 – Payment processor.**
**Stripe** processes all transactions.

*Acceptance criteria*
- Every completed transaction is visible in the Stripe Dashboard; no alternate or parallel payment processor is integrated.

**PAY-02 – Integration method (embedded Payment Element).**
The Checkout Page uses **Stripe's embedded Payment Element**: card fields are rendered directly on our page, and the green Pay button (CO-05) submits them. The integration accepts **credit and debit cards** (per GEN-07).

*Acceptance criteria*
- Card fields render in-page via the Stripe Payment Element (no redirect to a Stripe-hosted checkout page).
- A Stripe test credit card and a Stripe test debit card both complete a successful payment.

**PAY-03 – Successful-payment handling.**
On a **successful** payment, the customer is taken to the **Confirmation Page** (CONF-01), where the download link is presented (DEL-01), and Stripe issues the **email receipt** (CONF-02). Payment success must be confirmed **server-side** (for example, via Stripe webhook or server-side retrieval of the Payment Intent) before any download link is generated — a client-side redirect alone must not grant access to the product (see DEL-02).

*Acceptance criteria*
- Attempting to reach a valid download link by manipulating the client-side redirect without a genuine server-confirmed payment fails to produce a working download link.
- On a genuine successful payment, the customer reaches the Confirmation Page, a working download link is present, and the Stripe email receipt is sent.

**PAY-04 – Failed / declined-payment handling.**
The Checkout Page must handle payment **failures** (declines, errors, cancellations) gracefully by showing a clear message and allowing the customer to try again. No download link is generated for a failed or incomplete payment.

*Acceptance criteria*
- Submitting a Stripe test decline card produces a clear, non-technical on-page error message and returns the customer to a checkout state where they can retry.
- No download link, Confirmation Page access, or email receipt is produced following a declined or canceled payment.

**PAY-05 – Security & PCI compliance.**
Card details are captured and transmitted **exclusively via Stripe's Payment Element**, so raw card data never touches the operator's servers and PCI scope stays minimal (SAQ-A level where applicable). All checkout and payment interactions occur over **HTTPS**.

*Acceptance criteria*
- A browser network trace of a full checkout session shows raw card number/CVC transmitted only to Stripe domains, never to the operator's own backend.
- Checkout and payment pages are served exclusively over HTTPS; HTTP requests are redirected.

**PAY-06 – Stripe account configuration.**
The Stripe account must be configured for **USD**, **card** payments, **Stripe Tax**, and **automatic receipt emails** (see CONF-02). The customer's email address must be supplied to Stripe on the transaction so the receipt is sent. Because Stripe Tax needs the customer's location, the required billing/location details are collected at checkout. **Stripe Connect is not used** (single-operator, per GEN-03).

*Acceptance criteria*
- Stripe account settings show USD as the settlement currency, card payment methods enabled, Stripe Tax enabled, and automatic receipt emails enabled.
- A completed test transaction results in an email receipt delivered to the address entered at checkout.
- No Stripe Connect account or connected-account object is used anywhere in the integration.

**PAY-07 – Automatic tax code assignment by product type.**
Products vary in kind, and digital goods are taxed differently by category and jurisdiction. Each product therefore carries a **product type** recorded in the Administrative Interface (ADMIN-08). The system must maintain a **mapping from product type to the corresponding Stripe Tax product tax code** and apply the correct code **automatically** on every transaction, with no per-transaction operator action.

- a. Tax code selection is derived from the product's type at checkout; the operator does not choose a tax code per sale.
- b. Product types and their tax-code mappings must be **maintainable as configuration** by an authorized operator, so that new product types can be added without a code change or redeployment (see ADMIN-08).
- c. A product must not be purchasable without a product type that maps to a valid tax code; the system must prevent publication of a product in an unmapped state, or fall back to a defined default type, so that no sale proceeds untaxed by accident.

*Acceptance criteria*
- Two products of different product types produce different Stripe Tax product tax codes on their respective PaymentIntents (verifiable in the Stripe Dashboard).
- An operator can add a new product-type-to-tax-code mapping in the Admin Interface, and a product assigned that new type computes tax correctly at checkout — with no code deployment involved.
- Attempting to publish a product whose product type has no tax-code mapping is either blocked with a clear on-screen error, or the product is automatically assigned a defined default type — no product reaches a purchasable state with an unmapped type.

### 8.4 Confirmation Page & Email Receipt (CONF)

**CONF-01 – Confirmation page.**
After a successful payment, the system displays a **confirmation page** indicating the purchase succeeded and summarizing the transaction: the product, quantity, price, total paid (including tax), and the **Stripe receipt number** serving as the transaction reference (DEL-06). This page is the **delivery point for the purchased product** (see Section 8.5). The page must:

- a. Present the product download link prominently (DEL-01).
- b. Display the **receipt number**, clearly labeled, and advise the customer to keep it, noting that it also appears on their emailed receipt.
- c. Explain how to recover the download later and link to the recovery page (DEL-04).
- d. Restate the version policy in plain language (DEL-10b).

*Acceptance criteria*
- After a successful payment, the page displays the product name, quantity (1), price, tax-inclusive total, and the Stripe receipt number.
- A visible, clickable download link is present on the page.
- A link to, and explanation of, the recovery page is present.
- Plain-language version-policy text (e.g., "you will always receive the current version of this product") is present on the page.

**CONF-02 – Email receipt (Stripe).**
The customer receives an email receipt via **Stripe's built-in receipt system**, sent to the address collected at checkout (CO-06). Receipts are enabled and configured in the Stripe Dashboard (PAY-06); branding is limited to what Stripe's receipt template supports. **The Stripe receipt is a record of the financial transaction and does not carry the product download link** — delivery occurs on the Confirmation Page (DEL-01) and, thereafter, through the recovery page (DEL-04). The receipt is the customer's durable record of the **receipt number** required for recovery (see DEL-06).

*Acceptance criteria*
- A completed test purchase results in a Stripe-branded receipt email at the checkout-entered address.
- The email contains the transaction's receipt number and does not contain a download link.
- The receipt number in the email matches the one shown on the Confirmation Page exactly.

### 8.5 Digital Product Delivery & Recovery (DEL)

**DEL-01 – Download link on the Confirmation Page.**
Following a confirmed payment, the Confirmation Page must present a **single, clearly labeled download link** for the purchased product, delivering the deliverable defined in DEL-09 — the bare file for a single-file product, or the archive for a multi-file product. The link should indicate the **file name, type, and size**, so the customer knows what to expect before starting a download that may approach 1 GB.

*Acceptance criteria*
- Exactly one download link is shown per completed purchase.
- The file name, type, and size are shown adjacent to the link before the customer clicks.
- Clicking the link downloads the correct deliverable for the purchased product.

**DEL-02 – Download link security.**
Download links must be **tokenized and unguessable**, and must be issued only after **server-side confirmation of successful payment** (per PAY-03). Product files and archives must not be publicly browsable, enumerable, or retrievable via a predictable URL. A link must grant access only to the product belonging to the transaction that generated it.

Because **any file type** may be sold and single-file products are delivered as **bare files** (DEL-09f), every download must be served with an **attachment disposition so that the browser saves it rather than rendering it**. This is a hard requirement, not a nicety: without it, a product consisting of a single file of a browser-renderable type could execute in the site's own origin.

*Acceptance criteria*
- Two consecutive purchases produce download tokens with no discernible sequential/predictable relationship.
- Requesting the underlying file/archive storage path directly, bypassing the tokenized endpoint, returns 403/404 rather than the file.
- A download link generated for one transaction does not grant access to a different transaction's file.
- Downloading a bare-file (single-file) product of a browser-renderable type (e.g., HTML, PDF, image) triggers a "Save As"/attachment download rather than rendering in the browser.

**DEL-03 – Download link validity.**
Download links remain valid for **30 days** from purchase, with **unlimited downloads** within that window. The recovery page (DEL-04) can re-issue a valid link for **12 months** from purchase — the recovery window. Attempting to use an expired link must produce a clear, non-technical message explaining what happened and directing the customer to the recovery page or to support. A link must never expire **during** an in-progress download (see DEL-08).

*Acceptance criteria*
- A download link used on day 29 after purchase succeeds; the same link used after day 30 fails with a clear, non-technical expiry message that directs the customer to the recovery page.
- The same link can be used repeatedly (e.g., 5 separate downloads) within the 30-day window, all succeeding.
- The recovery page issues a working link at month 11 after purchase; the same request after month 12 returns a clear "no longer available" message.
- A download started before the 30-day expiry completes successfully even if the transfer crosses the expiry boundary while in progress.

**DEL-04 – Download recovery (self-service recovery page).**
A publicly accessible **Download Recovery page** allows a customer to re-obtain their download link **without an account**. The customer supplies identifying details (DEL-06); on a successful match, the page presents a valid download link for that transaction, delivering the **current version** of the product (DEL-10a). The recovery page must be:

- a. **Discoverable** — linked from the Confirmation Page (CONF-01), from site navigation or footer, and from any download-failure or expired-link message (DEL-03, DEL-05).
- b. **Self-service** — requiring no operator involvement in the normal case.
- c. **Bounded** — available for **12 months** from the date of purchase, per DEL-03.

*Acceptance criteria*
- The recovery page is reachable, without any login, from the Confirmation Page, from site navigation/footer, and from an expired-link error message.
- Submitting a correct email + receipt number pair for a purchase within 12 months returns a valid, working download link for the product's current version, with no operator action required.
- Submitting the same correct pair after the 12-month window returns a clear "recovery period has ended" message rather than a link.

**DEL-05 – Delivery failure handling.**
If a download cannot be served (file or archive missing, storage unavailable), the customer must see a clear message and a route to support and to the recovery page, and the incident must be logged for operator follow-up. A payment must never be silently completed without either successful delivery or a recorded failure.

*Acceptance criteria*
- Simulating a missing file or storage outage during a download attempt shows the customer a clear error message with links to support and to the recovery page.
- The failure appears as a logged, operator-visible entry (per ADMIN-07).
- No transaction exists in a state with neither a successful delivery record nor a logged failure.

**DEL-06 – Recovery inputs and the transaction reference.**
The recovery page requires the **customer email address** used at checkout, plus the **Stripe receipt number** as the transaction reference.

The Stripe receipt number is used because it is the identifier the customer **retains independently of the Confirmation Page** — it arrives in their emailed receipt (CONF-02). A reference that existed only on the Confirmation Page would fail for precisely the customers recovery exists to serve.

- a. The system must **capture and store the Stripe receipt number** against each transaction at the time of payment, so it can be matched during recovery.
- b. The receipt number must be **displayed on the Confirmation Page** (CONF-01b) as well as arriving by email.
- c. The Architect must confirm the point in Stripe's flow at which the receipt number becomes available, and direct the Implementer to handle the case where it is **not yet populated** when the Confirmation Page first renders — for example by displaying it once available, rather than showing the customer a blank or placeholder reference. *(See V-01.)*

*Acceptance criteria*
- Every completed transaction has a Stripe receipt number captured and stored, retrievable via the Admin Interface (ADMIN-07).
- The receipt number shown on the Confirmation Page matches the one in the emailed receipt exactly.
- Under a simulated delay in Stripe's receipt-number availability, the Confirmation Page updates to show the number once available, rather than displaying a blank or placeholder value indefinitely.

**DEL-07 – Recovery page abuse protection and privacy.**
Because the recovery page is unauthenticated and returns access to paid content, it must:

- a. **Rate-limit** attempts per IP address and per email address, and apply escalating delays or a challenge after repeated failures.
- b. Avoid **enumeration** — responses must not reveal whether a given email address or receipt number exists in the system; a failed match returns a single generic message.
- c. **Log** recovery attempts and successes for operator review (visible per ADMIN-07).
- d. Return a link only for the transaction matching **both** supplied values.

*Acceptance criteria*
- Scripted repeated failed attempts from a single IP trigger escalating delays, a challenge, or a block within the defined threshold.
- A recovery attempt with a valid email but wrong receipt number returns the exact same generic "no match found" message as one with a completely invalid email — no response differs based on which field was correct.
- Both successful and failed recovery attempts appear in the Admin log (ADMIN-07).
- A recovery attempt with a valid-but-unrelated email/receipt-number pair (each individually correct for a different transaction) returns no link.

**DEL-08 – Large downloads.**
A product may be up to **1 GB in total** (per GEN-02). Downloads must therefore:

- a. Support **resumable transfer** (HTTP range requests), so an interrupted download continues rather than restarting.
- b. Have server, proxy, and CDN **timeouts sized to accommodate slow connections** downloading a file of up to 1 GB.
- c. Ensure a download token does not expire **mid-transfer** (see DEL-03).

*Acceptance criteria*
- Pausing and resuming a ~1 GB download via a range-request-capable client (e.g., `curl -C -`, or a browser's native resume) continues from the interrupted byte rather than restarting.
- A full 1 GB download over a throttled connection (e.g., simulated 1 Mbps) completes without a server, proxy, or CDN timeout error.
- A download initiated before token expiry and still in progress at the expiry boundary completes successfully.

**DEL-09 – Product packaging.**
What the customer downloads depends on how many files the product contains:

- a. **Multi-file products** (two or more files) are delivered as a **single archive**; individual files are **not** downloadable separately. The archive expands to a **folder named after the product**. **ZIP** is the required format.
- b. **Structure.** The archive preserves the file and folder organization the operator arranged in the Administrative Interface (ADMIN-05), with human-readable file names.
- c. **Any file type** may be included, subject to the safe-delivery requirement in DEL-02.
- d. **Size.** The total size of a product's files must not exceed **1 GB**, whether the product comprises one file or many (see ADMIN-05a).
- e. **Generation.** An archive **should be generated once and cached** when the product is published or its files change, rather than rebuilt per purchase.
- f. **Single-file products** are delivered as the **bare file**, not wrapped in an archive. If an operator later adds a second file to a single-file product, the delivery format changes from bare file to archive; this is **expected behavior, not a defect**.

*Acceptance criteria*
- A product with 2+ files downloads as a single `.zip` that extracts to a folder named after the product, preserving the operator-arranged structure and file names.
- A product with exactly 1 file downloads as that bare file, with no zip wrapper.
- The archive for a given file set is generated once and reused across purchases (verifiable via unchanged archive hash/timestamp across two separate purchases of the same unmodified product), and is only regenerated after an operator-side file change.
- Attempting to save a product whose combined file size exceeds 1 GB is rejected.
- Adding a second file to a previously single-file product changes its delivery format to an archive on the next download, with no error raised.

**DEL-10 – Version policy and retention of purchased content.**
Superseded versions of a product are **not** retained. Accordingly:

- a. **Latest version.** A customer returning within the recovery window receives the product **as it currently stands**.
- b. **Disclosure.** This policy must be stated in plain, customer-facing language at the **point of purchase** and repeated on the **Confirmation Page** (CONF-01d).
- c. **Retention.** A product that has been purchased must remain retrievable for the full **12-month recovery window** (DEL-03), even if withdrawn from sale.
- d. **Operator safeguard.** Where an operator attempts an action that would leave an outstanding entitlement unfulfillable, the interface must **warn them and require explicit confirmation** (see ADMIN-01).

*Acceptance criteria*
- Replacing a product's file in the Admin Interface, then using a pre-existing recovery link for that product, delivers the new file content, not the originally purchased version.
- Version-policy disclosure text is visible on the Product Page and/or Checkout Page, and is repeated on the Confirmation Page.
- Marking a product unavailable, or removing it from the public catalog, does not break previously issued download links or recovery-page access for existing purchasers within their 12-month window.
- Attempting to permanently delete a product that has at least one purchase still inside its 12-month recovery window triggers a warning dialog requiring explicit confirmation before deletion proceeds; canceling the dialog aborts the deletion.

### 8.6 Administrative Interface (ADMIN)

The Administrative Interface is the operator's tool for managing the catalog. It is **in scope for this engagement**.

**ADMIN-01 – Product management.**
The interface allows an authorized operator to **create, edit, and remove products**, setting each product's title, vendor/brand name, price (USD), product type, description, and image(s). Removing a product must respect the retention rule in DEL-10c and trigger the safeguard in DEL-10d where outstanding recovery entitlements exist.

*Acceptance criteria*
- An operator can create a product supplying all fields in GEN-02, edit any field after creation, and remove a product.
- Deleting a product with an active recovery entitlement surfaces the DEL-10d confirmation warning; canceling aborts the deletion, and the product/content remains intact.

**ADMIN-02 – Rich-text description editing.**
The interface provides a **rich-text/advanced-formatting editor** for product descriptions, supporting the formatting rendered on the Product Page (per PP-08).

*Acceptance criteria*
- The editor toolbar supports headings, bold/italic, lists, links, line breaks, and image embedding.
- Content saved and reloaded in the editor round-trips without loss of formatting.
- A heading (or other structural element) applied in the editor renders as the equivalent element on the live Product Page.

**ADMIN-03 – Availability control.**
The interface lets the operator mark a product **available or unavailable**. Unavailable products trigger the customer notification and block purchase per GEN-05 / PP-07, without invalidating previously issued download links or removing retained content (DEL-10c).

*Acceptance criteria*
- Toggling a product to "unavailable" disables its Purchase button and shows the notification on the live Product Page.
- Toggling back to "available" restores the normal purchase flow without requiring any other field to be re-entered.
- Existing download links and recovery entitlements for that product continue to work while it is marked unavailable.

**ADMIN-04 – Access control.**
The interface must be **restricted to authorized operators** via authentication, entirely separate from the guest-checkout customer experience.

*Acceptance criteria*
- Accessing any admin route while unauthenticated redirects to a login prompt and exposes no product, transaction, or customer data.
- No path exists from the guest-checkout customer flow into any admin functionality.

**ADMIN-05 – Digital file management.**
The interface allows the operator to **upload, replace, organize, remove, and rename the file(s)** attached to each product — the content delivered per DEL-09. It must support **any file type** and **multiple files per product**, and must:

- a. Enforce the **1 GB cap on the product's total size across all its files**, showing cumulative size and remaining allowance, and reject an upload that would exceed the cap.
- b. Support **resumable or chunked upload** with clear progress indication.
- c. Allow the operator to arrange **files and folders** into the structure the customer will receive (DEL-09b).
- d. **Regenerate the cached archive** whenever a multi-file product's files change.
- e. Indicate to the operator **how the product will be delivered** — bare file or archive — before publishing.
- f. Store files so that they are retrievable only through a valid download token (per DEL-02).

*Acceptance criteria*
- Uploading files that would push a product's cumulative size over 1 GB is rejected with a clear message stating current usage and remaining allowance, and no partial upload is saved.
- Interrupting an in-progress large upload (tab close, network drop) and resuming continues rather than restarting from zero, with a visible progress indicator throughout.
- Reordering files/folders in the Admin UI is reflected in the structure of the next-generated archive.
- Changing a multi-file product's files causes the cached archive to be regenerated, verifiable by downloading and confirming the update is present.
- The Admin UI states whether the product will deliver as "bare file" or "archive," updating live as files are added or removed, before the operator publishes.
- Files are retrievable only via the tokenized download endpoint, not via any direct or static storage URL.

**ADMIN-06 – Image management.**
The interface allows the operator to **upload, reorder, and remove product images**, since image order determines the main image and the thumbnail sequence on the Product Page (PP-02, PP-03).

*Acceptance criteria*
- An operator can upload multiple images, reorder them, and remove one.
- The first image in the operator's ordered list becomes the Product Page's default main image, and the remaining order matches the thumbnail sequence.

**ADMIN-07 – Transaction and recovery visibility.**
The interface provides a **read-only view of completed transactions** (product, amount, customer email, timestamp, Stripe receipt number) and of **recovery attempts** (DEL-07c), sufficient for the operator to answer customer queries and, where the self-service route fails, manually re-issue a download link. Detailed financial reporting remains in the Stripe Dashboard.

*Acceptance criteria*
- The Admin Interface lists completed transactions with product, amount, customer email, timestamp, and receipt number, matching the corresponding Stripe Dashboard record for the same transaction.
- The Admin Interface shows a log of recovery attempts, both successful and failed.
- An operator can locate a specific transaction and manually view/re-issue its download link.

**ADMIN-08 – Product type and tax-code mapping.**
The interface allows the operator to assign a **product type** to each product and to **maintain the mapping between product types and Stripe Tax product tax codes** as configuration (per PAY-07b). The interface must make clear when a product type has no valid tax-code mapping and prevent such a product from being published (per PAY-07c).

*Acceptance criteria*
- An operator can create or edit a product-type-to-tax-code mapping without requiring a code deployment.
- Assigning a product type with no existing tax-code mapping to a product blocks publishing that product (or applies a defined default type), with a clear on-screen explanation of why.

## 9. Risks & Design-Time Verifications

**No business questions remain open.** All items raised during elaboration (Q-01 to Q-16, R-01 to R-12) have been answered by the client and are reflected in the requirements above and summarized in Section 8.1.

The following are **technical points the Architect must verify during design**, directing the Implementer accordingly. They are not decisions for the client, and none rises to the level of a Lead escalation unless the Architect, Product Owner, and Implementer disagree on the resolution; each is already carried inside the requirement it affects and is listed here for visibility, with the acceptance criterion that closes it out.

| # | Verification | Requirement | Closed when… |
|---|---|---|---|
| **V-01** | Confirm when Stripe populates the **receipt number** relative to payment confirmation, and handle the case where it is not yet available as the Confirmation Page renders. | DEL-06c, CONF-01b | A simulated delay in Stripe's receipt-number availability results in the page updating to show the number once available, per DEL-06's acceptance criteria. |
| **V-02** | Validate the **product-type-to-tax-code mapping** against Stripe Tax's current product tax codes before launch, and confirm the behavior of the no-valid-mapping safeguard. | PAY-07b, PAY-07c, ADMIN-08 | Each supported product type maps to a currently valid Stripe Tax code, and publishing an unmapped type is blocked, per PAY-07's and ADMIN-08's acceptance criteria. |
| **V-03** | Confirm that **attachment-disposition delivery** behaves correctly across the target Chromium-based browsers for the range of file types to be sold. | DEL-02, DEL-09f | A bare-file download of each representative file type (including browser-renderable types) triggers a save action rather than in-browser rendering, in Chrome and Edge. |

## 10. Requirement Traceability Index

| ID | Title |
|---|---|
| GEN-01 | Application scope and page inventory |
| GEN-02 | Product data |
| GEN-03 | Operator model (single-operator) |
| GEN-04 | Product type and delivery (digital download) |
| GEN-05 | Availability (no stock tracking) |
| GEN-06 | Guest checkout (no accounts) |
| GEN-07 | Currency & payment methods |
| GEN-08 | Responsive design & browser support |
| GEN-09 | Security baseline |
| PP-01 | Product Page — purpose |
| PP-02 | Main image window (1024x1024, fill and crop) |
| PP-03 | Additional images (thumbnail strip) |
| PP-04 | Product title (Impact, embedded; Arial fallback) |
| PP-05 | Vendor name (light gray, beneath title) |
| PP-06 | Price (bold, smaller than title, USD) |
| PP-07 | Purchase button (buy 1, straight to checkout, availability-aware) |
| PP-08 | Product description (advanced formatting) |
| PP-09 | Product Page — layout |
| CO-01 | Checkout Page — purpose |
| CO-02 | Subtotal display |
| CO-03 | Total display (Stripe Tax) |
| CO-04 | Order summary / line items |
| CO-05 | Green Pay button (embedded Stripe) |
| CO-06 | Email address collection |
| PAY-01 | Payment processor (Stripe) |
| PAY-02 | Integration method (embedded Payment Element) |
| PAY-03 | Successful-payment handling |
| PAY-04 | Failed / declined-payment handling |
| PAY-05 | Security & PCI compliance |
| PAY-06 | Stripe account configuration |
| PAY-07 | Automatic tax code assignment by product type |
| CONF-01 | Confirmation page |
| CONF-02 | Email receipt (Stripe) |
| DEL-01 | Download link on the Confirmation Page |
| DEL-02 | Download link security |
| DEL-03 | Download link validity |
| DEL-04 | Download recovery (self-service recovery page) |
| DEL-05 | Delivery failure handling |
| DEL-06 | Recovery inputs and the transaction reference |
| DEL-07 | Recovery page abuse protection and privacy |
| DEL-08 | Large downloads |
| DEL-09 | Product packaging |
| DEL-10 | Version policy and retention of purchased content |
| ADMIN-01 | Product management |
| ADMIN-02 | Rich-text description editing |
| ADMIN-03 | Availability control |
| ADMIN-04 | Access control |
| ADMIN-05 | Digital file management |
| ADMIN-06 | Image management |
| ADMIN-07 | Transaction and recovery visibility |
| ADMIN-08 | Product type and tax-code mapping |

## 11. Change Log

| Version | Date | Summary |
|---|---|---|
| 0.1 | Jul 22, 2026 | Initial draft with 16 open questions. |
| 1.0 | Jul 22, 2026 | Incorporated answers to Q-01 to Q-16; added Confirmation Page & email receipt and a provisional Administrative Interface section; raised R-01 to R-03. |
| 1.1 | Jul 23, 2026 | Incorporated answers to R-01 to R-03: Administrative Interface confirmed in scope and expanded; added Digital Product Delivery section; email receipt fixed to Stripe's built-in system; added email collection and server-side payment verification. Raised R-04 to R-06. |
| 1.2 | Jul 23, 2026 | Incorporated answers to R-04 to R-06: added self-service download recovery; added automatic tax-code assignment by product type; added large-file and multi-file requirements. Raised R-07 to R-10. |
| 1.3 | Jul 23, 2026 | Incorporated answers to R-07 to R-10: transaction reference fixed to the Stripe receipt number; size cap changed to 1 GB per product; delivery changed to a single archive; link validity confirmed at 30 days / 12-month recovery. Raised R-11 and R-12. |
| 1.4 | Jul 23, 2026 | Incorporated answers to R-11 and R-12: single-file products delivered as bare files (DEL-09f), with attachment-disposition strengthened accordingly (DEL-02); added DEL-10 (latest-version policy, disclosure, retention, operator safeguard). Added supporting clauses to CONF-01, ADMIN-01, ADMIN-03, ADMIN-05. Section 12 converted from open questions to design-time verifications (V-01 to V-03). All business questions resolved; final baseline. |
| 2.0 | Jul 27, 2026 | Restructured into a standard BRD template (Document Control, Executive Summary, Business Objectives, Stakeholders, Assumptions & Constraints). Added an **Acceptance Criteria** subsection under every requirement, giving QA testable, pass/fail conditions per ID. No requirement content, identifiers, or business decisions changed from v1.4 — this is a structural and traceability update only. |
| 3.0 | Jul 28, 2026 | Replaced the single "software development contractor" with a three-role delivery team: **Architect** (controls and designs the implementation, including the Section 9 design-time verifications), **Implementer** (writes the code and deploys to production), and **Lead** (final escalation point when the Architect, Product Owner, and Implementer cannot agree; sole approver of all git submissions). Expanded Section 5 into "Team Structure & Stakeholders" with role responsibilities and the escalation path. No requirement content, identifiers, or business decisions changed. |

---

*End of document. This version is the approved business baseline for the Technical Requirements Document.*
