# PSP Developer Portal

Orders · Payment Intents · Lifecycle · Marketplace ledgers · Credential intelligence

[00 · Strategy and positioning — what this package is for](#00-strategy-and-positioning) [01 · The resource model](#01-resource-model) [02 · The Order resource](#02-order-resource) [03 · The Payment Intent resource](#03-payment-intent) [04 · Operations and Attempts — authorization, capture, refund and everything between](#04-operations-and-attempts) [05 · The full payment lifecycle, from a Payment Intent's point of view](#05-payment-lifecycle) [06 · How the payment lifecycle reflects on the order](#06-order-payment-reflection) [07 · Disputes and pre-disputes](#07-disputes) [08 · Marketplaces, two ledgers, tax liability and dispute allocation](#08-marketplace-and-ledgers) [09 · Credential and Payments Intelligence](#09-credential-intelligence) [10 · NSF signals, credential registration and smart retries](#10-nsf-signals-and-retries) [11 · Industry playbooks — the same resources, five businesses](#11-industry-playbooks) [12 · Developer experience — the Payments Developer Portal (PDP)](#12-developer-experience) [13 · MCP server and agent skills](#13-mcp-and-skills) [14 · The application data model and its configuration](#14-data-model-and-configuration)

[API reference (OpenAPI) →](api-reference.html)

# 00 · Strategy and positioning — what this package is for

> Build the order and payment objects that the best omnichannel merchants, marketplaces, PayFacs, checkouts and agents would choose over Stripe's and Adyen's — and be honest about where they already lead.

## 1. The bet

ST-003 ("The Case for Intent") argues that the next decade of payments is about **intent**, not transactions: one durable object per purchase that the platform drives to an outcome across methods, rails, acquirers, retries and days — and proves it drove well. This package turns that argument into four buildable things:

1. **An Order resource** for commerce structure (catalog, lines, modifiers, sellers, fulfillment, returns, tax liability) that QSR, e-retail, retail, marketplaces and PayFacs can all use without building their own ledger.
2. **A Payment Intent resource** — one obligation to collect, ten states for every method (card, ACH, BNPL, RTP/FedNow, open banking, wallets, stored value, agent mandates).
3. **Operations and Attempts** — authorization, incremental, reauthorization, reversal, capture (single/multi), refund — as children of the intent, with lineage, and a full lifecycle that includes expiry, disputes and pre-disputes.
4. **Credential & Payments Intelligence** — insight on any credential, and NSF recovery with funds signals inside network rules.

Two ledgers (acquiring and commerce), a configuration model, an MCP server, agent skills and a developer portal make them usable.

## 2. Where Stripe and Adyen are today, and where this design aims to beat them

| Dimension | Stripe | Adyen | This design | Honest status |
| --- | --- | --- | --- | --- |
| Durable payment object | PaymentIntent (since 2019) | Payments API + sessions; no single intent object across methods | Payment Intent with ten method-neutral states, `authorization`, `finality`, `funds` blocks | Parity on concept; ahead on explicit expiry/finality/funds blocks |
| Commercial order object | Orders API (beta, retired); Checkout Sessions with line items | Line items on payments; no order resource with lifecycle | Full Order with five status fields, sellers, fulfillment-driven capture, returns | Ahead, if built |
| Expiring authorizations | Merchant must track `capture_before`; extended authorization on eligible cards | Merchant tracks; adjust/extend APIs | Platform-owned expiry with policy (`reauthorize`/`notify`/`cancel`), two reauthorization modes, recorded decision | Ahead |
| Multi-capture | Supported on eligible cards | Supported (partial captures) | Supported with sequence, fulfillment groups, line allocations | Parity + line attribution |
| Refunds vs disputes | Separate objects | Separate | Refunds per capture; refunds blocked on disputed amounts; alert-driven refunds link to the alert | Parity + safety rule |
| Pre-dispute | Integrated with some alert networks; Smart Disputes | RevenueProtect, dispute alerts | Alerts as first-class resources; RDR rules generated from the same policy; CE 3.0 auto-assembly | Parity; ahead only with execution |
| Marketplace fund flows | Connect: direct, destination, separate charges & transfers, `on_behalf_of` | Adyen for Platforms: split instructions, balance accounts, `platformChargebackLogic` | Six named fund flows mapped to both; rules engine for dispute allocation with simulation; two reconciled ledgers | Parity on flows; ahead on rule simulation and the commerce ledger keyed by order lines |
| Marketplace tax liability | Stripe Tax (facilitator support) | Partner-based | Per-line liability determination, ledgered by liable party | Design parity; execution depends on the tax engine partner |
| Decisions and proof | Adaptive Acceptance, opaque | RevenueAccelerate, opaque | Decision records with propensity, fallback and rejected options; holdout-measured value | Ahead (the claim CI-001 says survives) |
| Credential intelligence | Radar signals, card metadata | Card BIN lookup, RevenueProtect signals | One insight API: BIN, issuer, cost, risk, disputes, approval with intervals, strategy | Ahead on breadth and honesty (intervals, refusals) |
| NSF recovery | Smart Retries (Billing) | Auto Rescue | Credential registrations + funds signals + managed retries inside Visa/MC/Nacha rules, measured against a holdout | Parity; ahead if network funds programmes are secured |
| Agents | Agentic Commerce Protocol, MCP server | Agentic pilots | Agents as a channel on the same Order/Intent; MCP server with money-movement guards; skills | Parity |
| Bank-owned advantages | — | — | Own liquidity, payouts on RTP/FedNow, issuer-side intelligence within the information barrier (D35) | Only if D35 allows it |

The comparison column for competitors is a summary of publicly described capabilities and will drift; re-check it before using it externally.

## 3. Decisions this package takes (and you can overturn)

| # | Decision | Alternative | Why this one |
| --- | --- | --- | --- |
| P1 | External resource named `payment_intent` (the brief), not `payment` (ST-003 Option A) | Option A | The brief asked for it; the schema is name-independent. Publish only one |
| P2 | Refunds and disputes **are** in the ten external states | Keep them off the status (DOC-000 §05 open question) | Agents and merchants act on both |
| P3 | A won dispute restores the prior state; a lost one leaves `disputed` | Return to `captured` with `amount_charged_back` | "Captured" after a lost chargeback misleads |
| P4 | Authorization expiry cancels the intent only when nothing was captured and no reauthorization is permitted | Always cancel (Stripe-like) | Keeps the purchase's identity through backorders |
| P5 | Two reauthorization modes, chosen per intent (`auto`: debit/prepaid → reverse-then-reauth) | One mode | Credit and debit fail differently |
| P6 | Partial authorization modelled (`reject` / `accept_and_collect_remainder` / `accept_and_reduce`) | Leave unmodelled | ST-003 §07 names it a gap |
| P7 | `failed` is re-confirmable when `retryability.retryable` | Terminal; new intent per retry | One identity per purchase |
| P8 | ACH `captured` on acceptance with a finality block | `processing` through the return window | D86's proposal |
| P9 | The order has five status fields | One combined status | Five different questions |
| P10 | Two ledgers with a control-account invariant | One ledger with seller sub-accounts | Different keys (payment vs. line), different owners, same truth |
| P11 | Dispute allocation is a signed, simulated rule set, first match wins | Fixed per-seller liability flag | The market's strategies need predicates |
| P12 | No PAN in the MCP server, ever | PAN tools for agents | PCI scope |

## 4. Open items before anyone builds this

1. **Network and Nacha rule values** in `config/` are marked `verify_before_production`. Confirm with scheme compliance.
2. **Network funds-availability notifications**: the API is ready; whether Visa/Mastercard offer a push programme for this use is a commercial negotiation. Until then, MACs, open banking and the internal model carry it.
3. **Tax regimes**: confirm every regime and threshold with tax counsel; choose the tax-engine partner.
4. **Information barrier (D35)**: decide which issuer-side signals, if any, may reach credential intelligence.
5. **Option A vs. this package's naming (P1)** — settle before the contract is published (D85).
6. **Data classification and retention per domain** (ST-003 §31 gap) — `platform.yaml` has placeholders only.
7. **Sandbox fidelity**: test clocks and scenario cards are specified, not built; they are what makes the lifecycle learnable.

# 01 · The resource model

> One durable object per purchase, driven by the platform through as many attempts as it takes, reported as one thing — and an optional commercial object above it that knows *what* was bought, *from whom*, and *who owes what to whom*.

This chapter is the map. Every later chapter zooms into one box on it.

## 1. The identity hierarchy

ST-003 §24 settles the hierarchy before the contract is published (D85). This package adopts it as written and adds the commerce layer above it.

```
Order (ord_)                       what was bought, from which sellers, on what terms
 ├── Seller order (so_)            the slice of the order one seller is responsible for
 ├── Line item (li_)               one sellable thing, with modifiers, discounts, tax lines, seller
 ├── Fulfillment group (fg_)       how and when a set of lines reaches the buyer
 ├── Collection plan               how the order total will be collected (now, on shipment, deposit, split tender…)
 └── Payment Intent (pi_)          one obligation to collect, in one method — many per order
      ├── Operation (op_)          one instruction: authorize, reauthorize, capture, refund, reversal…
      │    └── Attempt (att_)      one dispatch to one acquirer or rail
      │         └── External ref   network transaction id, ARN, ACH trace, BNPL order id
      ├── Dispute (dp_)            the network or provider says the payer is contesting money
      └── Dispute alert (dpa_)     a pre-dispute signal (Ethoca, CDRN, RDR, Order Insight, inquiry)

Ledger entries (je_)               two ledgers: acquiring (money) and commerce (who owes whom)
Execution plan (exec_id@version)   a reference carried on every Attempt — not a level
Decision record (dec_)             a reference carried on every Attempt — propensity, fallback, rejected
```

Three rules hold the tree together:

1. **An identifier names exactly one thing.** The order is the commercial transaction; the Payment Intent is the obligation to collect; the operation is the instruction (and carries the idempotency key); the attempt is the dispatch. Nothing in the API ever uses one id for two of these.
2. **Intent is immutable; execution is versioned** (ST-003 A1). The amount, currency, method and mandate on a Payment Intent change only through an explicit, versioned *amendment* (`intent_version`). How the platform tries — which acquirer, which credential, how many retries, a reauthorization — never edits the intent.
3. **Lineage is complete from Order to ledger.** Every ledger entry references the event that caused it and, where one exists, the operation, the attempt, the order line and the seller. The nine questions in ST-003 §32 can be answered from the record alone.

## 2. Resources at a glance

| Resource | Prefix | Created by | Mutable by merchant? | Purpose |
| --- | --- | --- | --- | --- |
| Catalog item / variant | `prd_` / `var_` | Merchant or seller | Yes (versioned) | What can be sold: SKUs, modifiers, price books, tax codes |
| Order | `ord_` | Merchant, checkout session, POS, agent | Yes, until locked by its status | The commercial transaction |
| Seller order | `so_` | Platform, derived from order lines | No (derived) | One seller's slice: lines, fees, tax responsibility, payout |
| Payment Intent | `pi_` | Merchant, order, session | Amendments only (versioned) | Durable obligation to collect, any method |
| Operation | `op_` | Merchant call or platform policy | No | One instruction with its idempotency key |
| Attempt | `att_` | Platform only | No | One dispatch; read by advanced clients |
| Dispute | `dp_` | Network/provider via platform | Evidence and acceptance only | Contested money and its resolution |
| Dispute alert | `dpa_` | Alert networks via platform | Resolve/decline | Pre-dispute deflection |
| Seller | `sel_` | Platform | Yes | A party that sells on a marketplace, with liability settings |
| Allocation | `alc_` | Platform, from rules | No (derived; adjustable by adjustment) | Who earns what share of a payment line |
| Transfer / payout | `tr_` / `po_` | Platform | No | Movement of funds between balances / to a bank |
| Ledger entry | `je_` | Platform only, from journal | Never | Double-entry truth, two ledgers |
| Credential insight | `ci_` | Merchant / platform | No | What the platform knows about a credential |
| Credential registration | `crg_` | Merchant | Cancel only | Enrol a credential for funds / lifecycle notifications |
| Funds signal | `fsg_` | Platform | No | "This credential can probably be retried now" |

## 3. Four state models, never collapsed

ST-003 §28 insists on four separate state models. This package keeps them separate on every resource and adds a fifth for commerce.

| Model | Where it lives | Example values | Who reads it |
| --- | --- | --- | --- |
| **Commerce** | `order.status`, `order.fulfillment_status` | `confirmed`, `in_progress`, `partially_fulfilled`, `completed` | Merchant, buyer, seller |
| **Payment** (ten states) | `payment_intent.status` | `requires_action`, `processing`, `authorized`, `partially_captured`, `captured`, `failed`, `canceled`, `partially_refunded`, `refunded`, `disputed` | Every merchant and every agent |
| **Operation and attempt** | `operation.status`, `attempt.outcome` | `succeeded`, `failed`; `approved`, `partially_approved`, `declined`, `timeout`, `unknown` | Advanced clients, operations |
| **Rail** | `attempt.rail_state` | `presented`, `cleared`, `settled`; `in_return_window`, `returned` | Operations, reconciliation, disputes |
| **Financial** | `payment_intent.funds`, ledger | `receivable`, `pending`, `available`, `reserved`, `paid_out`, `returned` | Finance, treasury, sellers via balances |

The rule that follows: **the Payment Intent's state stops changing at capture while the financial state moves four or more times** (settlement, availability, payout, chargeback). Funds join the intent through the financial model, never by inventing more payment states.

## 4. How the order sits on the Payment Intent

The order never moves money itself. It owns a **collection plan** that says how its balance will be collected, and it creates Payment Intents to execute that plan.

```mermaid
flowchart LR
  subgraph Order["Order ord_ · $118.00"]
    L1["li_1 · Headphones · seller A · $60"]
    L2["li_2 · Case · seller B · $40"]
    L3["li_3 · Shipping · $8"]
    T["Tax · $10 · marketplace facilitator"]
  end
  CP["Collection plan<br/>authorize now, capture per shipment"]
  Order --> CP
  CP --> PI1["pi_1 · card · $118.00<br/>capture_method: multi"]
  CP -. split tender .-> PI0["pi_0 · gift card · $0 (unused)"]
  PI1 --> OP1["op_1 AUTHORIZE $118"]
  PI1 --> OP2["op_2 CAPTURE $70.00 (seq 1, seller A shipment)"]
  PI1 --> OP3["op_3 CAPTURE $48.00 (seq 2, final, seller B shipment)"]
  OP1 --> A1["att_1 acquirer A · declined (soft)"]
  OP1 --> A2["att_2 acquirer B · approved"]
```

- **Payment allocations** (`payment_intent.allocations[]`) say which order lines each Payment Intent pays for. They are what lets a refund, a dispute or a marketplace payout be attributed to the right seller and the right tax line without guessing.
- An order can hold **many Payment Intents** (split tender, deposit then balance, re-collection after an expired authorization, an exchange that adds money) and a Payment Intent belongs to **at most one order**.
- A Payment Intent can exist **without an order** — a merchant with its own OMS integrates at the intent level only, and passes `order_reference` for lineage (the "OMS branch rule").

## 5. Method versus rail

ST-003 §09: the customer picks the **method**; the platform picks the **rail**; the attempt records which.

| Method (`payment_method.type`) | Rails the platform may choose | Has an authorization? | Finality |
| --- | --- | --- | --- |
| `card` (credit) | Visa, Mastercard, Amex, Discover | Yes | At settlement; disputable for months |
| `card` (debit) | Card network, or a PIN/PINless debit network (Reg II) | Yes | As above |
| `ach_debit` | ACH, same-day ACH | No (account validation instead) | When the return window closes; `captured` on acceptance (D86) |
| `bank_transfer` / `pay_by_bank` | RTP, FedNow, open banking, ACH fallback | Consent | Immediately (RTP/FedNow) |
| `bnpl` | The provider's own funding arrangement | Yes, held by the provider | Provider-defined; disputes run through the provider |
| `wallet` | The funding instrument underneath (network token or bank) | As underneath | As underneath |
| `gift_card` / `store_credit` | Internal stored-value ledger | Reservation | Immediate (internal) |
| `agent_mandate` | Whatever credential the mandate permits | Yes | As underneath |

A rail cannot be enabled until it declares seven things (ST-003 gate G2): its states, reversibility, finality point, return window, where authentication sits, recovery actions and dispute rights. Those declarations are what the lifecycle chapter reads to decide, for example, that an ACH debit has no reversal after submission.

## 6. Where each concern is decided

| Concern | Decided by | Recorded on |
| --- | --- | --- |
| What is sold, at what price, with which tax code | Catalog and order | Order line |
| Who is the merchant of record, who is liable for tax, refunds and disputes | Marketplace configuration (fund-flow model + rules) | Seller order, allocation |
| Which methods are offered, in what order | Session (decision with evidence) | Session decision record |
| Which rail, credential, acquirer, authentication | Decision Platform inside policy | Attempt (`decision_ref`, `exec_id`) |
| Whether and when to retry or reauthorize | Execution plan's attempt strategy, inside network rules | Attempt `origin` |
| When money is available, held, paid out | Funds management from the ledger | Ledger, payout |
| Who pays for a lost dispute | Dispute allocation rules | Dispute `allocation`, commerce ledger |

## 7. Naming note

ST-003 Option A names the external resource **Payment** and keeps **Payment Intent** internal. This package uses `payment_intent` as the external name because that is the brief. Nothing in the schema depends on the word; if Option A holds, rename the path segment and the `object` value and nothing else changes. Do **not** publish both names — that is finding 8 ("two intents") again.

# 02 · The Order resource

> The order is the commercial truth: what was bought, from whom, for how much, with what tax and discounts, delivered how — and how its balance will be collected. It is built on Payment Intents; it never moves money itself.

The Order is **optional** (ST-003 §07, the OMS branch rule). Enterprises with an OMS can integrate at the Payment Intent level and pass an `order_reference`. Everyone else — small business, QSR, marketplaces, PayFacs, agentic checkouts, a hosted checkout — uses the Order, because it is what makes split tender, split shipment, marketplace allocation, line-level refunds and line-level disputes possible without the merchant building a ledger.

## 1. What an order must be able to express

The design was tested against these use cases. Each one is a worked example in [11 · Industry playbooks](#11-industry-playbooks).

| Industry | Use cases the model must carry |
| --- | --- |
| **QSR** | Combos and nested modifiers ("no onions", "extra shot", "size: large"); kitchen-station routing; order-ahead with a pickup time; drive-thru and kiosk; tip added after authorization; bar tabs with incremental authorization; pay-at-counter split by guest; third-party delivery (aggregator as channel, not seller); offline (store-and-forward) authorizations; loyalty redemption |
| **E-retail** | Cart → checkout → order; split shipments from several warehouses (multi-capture); backorders and pre-orders (authorization expiry, reauthorization, $0 verification then charge); BOPIS and curbside; subscriptions and replenishment; returns by mail with partial refunds; exchanges; gift cards and store credit; promotions funded by different parties |
| **Retail (card present)** | Basket at POS; multi-tender (cash + gift card + card); EMV, contactless, PIN debit; layaway (deposit then balance); returns without receipt; unreferenced refunds; even and uneven exchanges; endless aisle (order in store, ship from DC); offline mode |
| **Marketplace / platform** | Lines from several sellers in one checkout; commission and fee schedules; marketplace-facilitator tax; seller-funded vs marketplace-funded promotions; per-seller fulfillment; per-seller refunds; dispute pass-through rules; seller payouts and reserves |
| **PayFac / ISV** | Sub-merchant as merchant of record; platform fees; onboarding and risk per sub-merchant; liability waterfall |
| **Agentic** | An agent creates the order under a delegated mandate; the order records the instruction reference and the authority evidence; the mandate bounds the collection plan |

## 2. Anatomy

```
Order
├── identity           id, version, merchant_account, platform_account, channel, industry_profile, external refs
├── parties            customer (or guest), buyer agent (mandate ref), sellers (derived), staff (server, cashier)
├── line_items[]       product/variant/sku, quantity, unit price, modifiers[], bundle components[], discounts[],
│                      tax_lines[], seller_id, fulfillment_group_id, quantities (ordered/fulfilled/canceled/returned/refunded)
├── adjustments        order-level discounts[], fees[] (service, delivery, bag, surcharge), tips[], shipping_lines[]
├── tax                tax_lines[] with jurisdiction, rate, liable_party, collected_by, remitted_by, inclusive flag
├── totals             subtotal, discounts, tax, fees, tips, shipping, total; authorized, collected, refunded, disputed, balance_due
├── fulfillment_groups[]  method, location, promised window, lines, shipments[], capture_trigger, status
├── collection_plan    strategy, schedule[], tenders[], expiry and reauthorization policy
├── payments[]         Payment Intent refs with allocations[] (which lines each one pays for)
├── tenders[]          non-PSP tenders recorded on the order: cash, external gift card, check, house account
├── seller_orders[]    derived: one per seller, with commission, tax responsibility, liability settings
├── returns[]          RMAs: lines, reason, condition, disposition, refund plan, exchange links
├── statuses           status, payment_status, fulfillment_status, settlement_status, dispute_status
└── timeline[]         every event that changed the order, with its cause (payment event, fulfillment, staff action)
```

The JSON Schema is `Order` in [`openapi/schemas/orders.yaml`](../../openapi/schemas/orders.yaml); the tables are in [`data-model/schema.sql`](../../data-model/schema.sql) under the `commerce` schema.

### 2.1 Line items

A line item is one sellable thing at one price. Everything a refund, a dispute, a tax remittance or a payout needs to attribute money correctly lives on it.

| Field | Why it is there |
| --- | --- |
| `type` | `product`, `service`, `gift_card` (a liability, not revenue), `deposit`, `fee`, `shipping`, `tip`, `bundle`, `custom` |
| `catalog` | `product_id`, `variant_id`, `sku`, `catalog_version` — the price and tax code are snapshotted onto the line; later catalog edits never change a placed order |
| `quantity`, `unit_price`, `unit_of_measure` | Decimal quantity for weighed goods (deli, fuel); `unit_price` in minor units at catalog precision |
| `modifiers[]` | Nested: a modifier can carry its own price, quantity, tax code and child modifiers (QSR "combo → drink → size → extra shot") |
| `components[]` | Bundle composition with allocated price per component, so a partial return of a bundle can be priced |
| `discounts[]` | Each with `funded_by` (`merchant`, `marketplace`, `seller`, `manufacturer`, `split`) — essential for the commerce ledger |
| `tax_lines[]` | Per jurisdiction, with `liable_party`; see [08 · Marketplace and ledgers](#08-marketplace-and-ledgers) |
| `seller_id` | The seller responsible for the line; `null` for single-merchant orders |
| `fulfillment_group_id` | Which fulfillment delivers it; drives capture-on-shipment |
| `quantities` | `ordered`, `allocated`, `fulfilled`, `canceled`, `returned`, `refunded` — refunds are bounded by these, not by money alone |
| `attributes` | `digital`, `age_restricted`, `hazmat`, `perishable`, `kitchen_station`, `requires_id`, `prescription` |
| `status` | `open`, `allocated`, `in_fulfillment`, `fulfilled`, `canceled`, `returned`, `partially_returned` |

### 2.2 Fulfillment groups

| Method | Industry | Capture trigger (default) |
| --- | --- | --- |
| `ship` | E-retail, marketplace | On shipment of the group (multi-capture) |
| `pickup_in_store` / `curbside` | E-retail, retail, QSR | On handover |
| `dine_in` / `takeout` / `drive_thru` / `counter` | QSR | On order close (after tip) |
| `delivery_first_party` / `delivery_third_party` | QSR, grocery | On dispatch or on delivery (merchant choice) |
| `digital` | All | Immediately |
| `service_appointment` | Services | On completion, or a deposit at booking |
| `carry_out` | Retail POS | Immediately (sale) |

Each group carries `promised_at` / `promised_window`, `location_id`, `shipments[]` (carrier, tracking, delivered_at, proof of delivery — dispute evidence), and `status`.

### 2.3 The collection plan

The collection plan is the bridge from commerce to payments. It is declared once and executed by the platform.

| Strategy | What the platform does | Typical use |
| --- | --- | --- |
| `pay_now` | One Payment Intent, automatic capture | Digital goods, QSR counter, POS sale |
| `authorize_then_capture_on_fulfillment` | One Payment Intent, `capture_method: multi`; capture per fulfillment group as it ships; final capture releases the remainder | E-retail, marketplace |
| `authorize_then_capture_on_close` | Authorize at open; incremental authorizations; capture with tip at close | Bar tabs, table service, hotel, car rental |
| `deposit_then_balance` | Intent 1 for the deposit; intent 2 (MIT, stored credential) for the balance on a schedule | Layaway, made-to-order furniture, services |
| `installments` | One intent per installment under a mandate | Merchant-funded installments |
| `bnpl` | One intent with `payment_method.type: bnpl`; the provider pays the merchant and collects from the buyer | Pay-later |
| `split_tender` | Ordered tenders: gift card, store credit, loyalty, then card for the remainder | Retail, e-retail |
| `pay_at_pickup` / `pay_on_delivery` | Order confirmed with no intent; intent created at handover | Order-ahead, COD markets |
| `verify_now_charge_later` | $0 verification (stored credential consent), intent created at release | Pre-orders, try-before-you-buy |
| `invoice` | Intent created with a hosted payment link and due date | B2B, services |

Collection-plan options that matter for the lifecycle:

- `authorization_expiry_policy`: `reauthorize` (default when the customer consented to a stored credential), `notify`, `cancel_order_lines`, `collect_new_payment`.
- `reauthorization_mode`: `reauth_then_reverse` or `reverse_then_reauth` — see [05 · Payment lifecycle](#05-payment-lifecycle) §4.
- `partial_authorization`: `accept_and_collect_remainder` (retail split tender) or `reject` (e-retail default).
- `overcapture_tolerance`: e.g. 20% for tips in table-service restaurants, subject to network rules.
- `release_on_cancel`: whether canceling lines releases the authorization hold immediately (partial reversal) or at the final capture.

## 3. Statuses

An order has five status fields because it is five different questions. Collapsing them is how commerce platforms end up with `status: "partially_shipped_refund_pending"`.

### 3.1 `status` — the commercial lifecycle

```mermaid
stateDiagram-v2
  [*] --> draft
  draft --> pending: place
  draft --> expired: hold expires
  pending --> confirmed: collection plan satisfied for placement
  pending --> on_hold: risk review / payment requires action
  on_hold --> confirmed: released
  on_hold --> canceled: rejected
  pending --> canceled: customer or merchant cancels
  confirmed --> in_progress: first line enters fulfillment
  in_progress --> completed: all lines fulfilled or canceled, balance collected
  confirmed --> canceled: all lines canceled before fulfillment
  completed --> closed: return window and dispute window elapsed or settled
  in_progress --> on_hold: payment exception (expired auth, failed capture)
  closed --> [*]
  canceled --> [*]
  expired --> [*]
```

| Status | Meaning | Mutable? |
| --- | --- | --- |
| `draft` | Cart / open ticket. Lines and prices can change; an inventory hold may exist | Fully |
| `pending` | Placed; the collection plan's placement condition is not yet met (e.g. 3DS, BNPL redirect, ACH validation) | Lines locked; customer details editable |
| `on_hold` | Placed but blocked: risk review, payment exception, address verification | Only by resolving the hold |
| `confirmed` | Placement condition met (authorized, paid, or confirmed with pay-at-pickup) | Lines may be canceled or amended (amendment creates a new order version and, if needed, an incremental authorization or a new intent) |
| `in_progress` | At least one line is in fulfillment | Unfulfilled lines may be canceled |
| `completed` | Every line is fulfilled or canceled, and the collectable balance is collected | Returns and refunds only |
| `closed` | Past the return window and the dispute window, or explicitly closed; the order is immutable apart from disputes arriving late | Disputes only |
| `canceled` | Nothing will be fulfilled; every authorization released or refunded | No |
| `expired` | A draft or pending order whose hold or payment window lapsed | No |

### 3.2 `payment_status` — the collection lifecycle

This is the projection of every Payment Intent on the order onto one value. It is the `Order` state set of PD-001 §03 (`CREATED`, `COLLECTING`, `PARTIALLY_COLLECTED`, `FULLY_COLLECTED`, …) refined to carry authorization and post-collection states.

| `payment_status` | Derived when |
| --- | --- |
| `unpaid` | No intent has reached `authorized` or `captured`; nothing collected |
| `requires_action` | The intent that the placement condition depends on is `requires_action` |
| `authorized` | Σ capturable authorizations ≥ balance due; nothing captured yet |
| `partially_authorized` | Some, not all, of the balance is authorized (split tender in progress; partial authorization accepted) |
| `partially_collected` | 0 \< collected \< total due |
| `collected` | Collected = total due (after line cancellations) |
| `partially_refunded` | Some collected money refunded; order not fully refunded |
| `refunded` | Everything collected has been refunded |
| `payment_exception` | An authorization expired without reauthorization, a capture failed, or an ACH debit returned NSF — and the balance is no longer covered |

`dispute_status` is kept apart from `payment_status` because a dispute contests money that *was* collected; the order's collection did not un-happen.

### 3.3 The other three

- `fulfillment_status`: `unfulfilled`, `partially_fulfilled`, `fulfilled`, `partially_returned`, `returned`, `canceled`.
- `settlement_status`: `unsettled`, `discharging` (captured, awaiting settlement or seller payouts), `settled` (all captured money settled and all seller obligations discharged) — the PD-001 `DISCHARGING`/`SETTLED` states.
- `dispute_status`: `none`, `alerted` (pre-dispute alert received), `inquiry`, `open`, `won`, `lost`, `partially_lost`.

How each Payment Intent event moves these five fields is the subject of [06 · How the payment lifecycle reflects on the order](#06-order-payment-reflection).

## 4. Amendments and versioning

An order is versioned (`order.version`, optimistic concurrency via `If-Match`). Every change after placement is an **amendment** with a reason and an actor:

| Amendment | Payment consequence |
| --- | --- |
| Cancel a line before fulfillment | Partial reversal of the authorization (if `release_on_cancel: immediate`) or reduce the final capture |
| Add a line / upsize | Incremental authorization if the method and MCC support it; else a new Payment Intent for the difference |
| Change price (price match, goodwill) | Reduce capture, or refund after capture |
| Substitute an item (grocery) | Capture the actual amount; within overcapture tolerance or with incremental authorization |
| Add a tip | Capture above authorization within tolerance (table service), or incremental authorization |
| Change fulfillment method / address | Re-run tax; may change seller of record for tax; may change capture trigger |

The Payment Intent's own `amount` follows its rule (A1): an amendment creates `intent_version + 1` with the reason, and the operations that follow reference that version. History is never rewritten.

## 5. Returns and exchanges

A return (`returns[]`, prefix `rma_`) names lines and quantities, reason, condition, and disposition (restock, refurbish, destroy, return-to-seller). Its **refund plan** decides:

- the amount per line (unit price less allocated discounts, plus the line's tax, plus shipping if the policy refunds it, less restocking fee);
- the **refund route**: original payment method (default, and required by many network rules for card), store credit, gift card, or an alternate method when the original cannot receive credit (closed account, expired BNPL plan);
- which Payment Intent and, for multi-capture intents, which capture each refund draws on (proportional to the allocations, LIFO, or explicit);
- in a marketplace, which seller balance is debited (the seller of the line, unless the platform's policy absorbs it).

An **exchange** is a return plus a new line on the same order (even exchange: no money moves; uneven: a new intent for the difference or a refund for the surplus). Exchanges keep one order so dispute evidence shows the customer received a replacement.

## 6. Events

Order events are emitted in addition to (and correlated with) Payment Intent events. The full catalog is in [12 · Developer experience](#12-developer-experience) §5. The ones every integration handles:

`order.created`, `order.placed`, `order.confirmed`, `order.on_hold`, `order.updated` (amendment), `order.fulfillment_updated`, `order.payment_status_changed`, `order.payment_exception`, `order.completed`, `order.canceled`, `order.return_created`, `order.refunded`, `order.dispute_updated`, `order.closed`.

Every order event carries `cause` — the Payment Intent event, fulfillment event or staff action that produced it — so an integrator can always answer "why did my order move?".

## 7. What the order deliberately does not do

- **It does not choose the rail, acquirer, credential or authentication.** Those are platform decisions on the attempt.
- **It does not retry payments.** It declares a policy (reauthorize, notify, cancel lines); the platform executes it on the Payment Intent.
- **It does not hold balances.** Seller balances, reserves and payouts are the commerce ledger's; the order references them.
- **It does not replace an OMS for enterprises that have one.** Inventory, warehouse orchestration and carrier booking stay in the merchant's systems; the order receives their events (`fulfillment_updated`) because the payment lifecycle depends on them.

# 03 · The Payment Intent resource

> A durable commitment to collect an amount, in one method, under one mandate and one authentication context — created once, confirmed once, and driven by the platform through as many operations and attempts as it takes. Ten states, the same meaning for every method.

This chapter specifies the resource. How it moves through time — authorization, expiry, reauthorization, captures, refunds, disputes — is [05 · Payment lifecycle](#05-payment-lifecycle).

## 1. Principles carried from ST-003

| # | Principle | What it means on this resource |
| --- | --- | --- |
| A1 | Intent is immutable; execution is versioned | `amount`, `currency`, `payment_method`, `mandate` change only by amendment (`intent_version`); retries, reroutes and reauthorizations never edit them |
| A3 | Internal states are many; external states are ten | Fifteen internal states map onto the ten; internal states are never serialized |
| A4 | Unknown is a state with an owner | A timeout after dispatch leaves the intent in `processing` with an owned recovery case — never an empty response |
| — | Authentication binds to the intent | A 3DS result carries forward to every later attempt (until it is no longer valid for the amount or acquirer) |
| — | Idempotency on every mutating call | The operation id carries the key; a retry after a timeout returns the same intent |
| A2 | The client picks the method; the platform picks the rail | `payment_method` on the intent; `rail` on the attempt |

## 2. The ten states

```mermaid
stateDiagram-v2
  [*] --> requires_action: needs customer (3DS, redirect, BNPL, bank consent, card on terminal)
  [*] --> processing: confirmed, no action needed
  requires_action --> processing: action completed
  requires_action --> canceled: abandoned / expired
  processing --> requires_action: step-up requested
  processing --> authorized: authorization approved (manual capture)
  processing --> captured: approved + automatic capture, or ACH accepted (D86)
  processing --> failed: declined / not retryable / budget exhausted
  failed --> processing: re-confirm (only if retryable and within window)
  authorized --> partially_captured: non-final capture
  authorized --> captured: final capture
  authorized --> canceled: void / authorization expired without reauthorization
  partially_captured --> partially_captured: further non-final capture
  partially_captured --> captured: final capture (remainder released)
  captured --> partially_refunded: partial refund
  partially_captured --> partially_refunded: refund against a capture
  partially_refunded --> partially_refunded: further partial refund
  partially_refunded --> refunded: cumulative refunds = captured
  captured --> refunded: full refund
  captured --> disputed: dispute opened
  partially_refunded --> disputed: dispute opened
  disputed --> captured: dispute won (restores prior state)
  disputed --> partially_refunded: won, prior state was partially_refunded
  disputed --> disputed: lost (terminal for the dispute)
```

| State | Meaning — the same for every method | Card | ACH debit | BNPL | RTP / FedNow |
| --- | --- | --- | --- | --- | --- |
| `requires_action` | The customer (or their agent) must do something before the platform can proceed | 3DS challenge; present card at terminal | Micro-deposit / instant verification | Redirect to provider | Bank consent (open banking) |
| `processing` | The platform is working; nothing for the merchant to do. Includes owned unknown outcomes and scheduled retries | Dispatched, timed out and recovering, retry scheduled | Submitted, awaiting acceptance | Provider decisioning | Instructed |
| `authorized` | Money is **promised, not moved**. A hold exists and can be captured until `authorization.expires_at` | Issuer approved | — (ACH has no authorization) | Provider approved the plan | — |
| `partially_captured` | Some of the authorization captured; the remainder is still capturable | Multi-capture | — | Provider partial capture | — |
| `captured` | Money will move / has moved; `finality` says how final it is | Captured, awaiting clearing | Accepted by ODFI (D86), in return window | Captured; provider pays merchant | Settled and final |
| `failed` | The platform could not collect. `retryability` says if a re-confirm can succeed | Declined | Rejected pre-submission | Provider declined | Rejected |
| `canceled` | Will not collect. `cancellation_reason` includes `authorization_expired` | Voided / expired | Canceled before submission | Canceled | — |
| `partially_refunded` | Some captured money returned to the payer | Partial refund(s) | Partial credit entry | Provider partial refund | Partial return credit |
| `refunded` | All captured money returned | Full refund | Full credit | Full refund | Full return |
| `disputed` | The payer is contesting money through the network or provider | Chargeback | Unauthorized return (R05/R07/R10/R11/R29) | Provider dispute | Return request with fraud claim |

### Rules about states

1. **No generic success.** `authorized` and `captured` stay distinct; settlement lives on `funds`, never on `status`.
2. **`failed` is terminal unless the canonical result says it is retryable.** If `last_result.retryability.retryable = true` and `retry_window_ends_at` is in the future, the merchant (or an agent) may re-confirm the same intent — no new intent, no second identity. Managed retries (NSF schedules) keep the intent in `processing` with `retry_schedule` populated instead.
3. **An expired authorization cancels the intent only when nothing was captured and no reauthorization is permitted.** Otherwise the platform reauthorizes inside the intent (state stays `authorized` / `partially_captured`); see [05](#05-payment-lifecycle) §4.
4. **`disputed` reflects an open dispute.** When a dispute is won the intent returns to the state it held before; when lost, the intent stays `disputed` and `amount_charged_back` records the loss. A second dispute on the same intent (e.g. a different capture) re-enters `disputed`.
5. **Refunds and disputes are in the external status** (this package resolves the open question in DOC-000 §05 that way, because agents and merchants act on both). Their detail lives on operations and disputes.

## 3. Internal states (never serialized)

The fifteen internal states of PD-001 §14 and the `src/domain/states.ts` mapping are kept. This package adds four lifecycle states, each mapped:

| Internal state | External | Added here? |
| --- | --- | --- |
| `AUTHORIZATION_DISPATCHED`, `AUTHORIZATION_UNKNOWN`, `PROCESSOR_TIMEOUT`, `NETWORK_TIMEOUT` | `processing` | — |
| `STEP_UP_PENDING` | `requires_action` | — |
| `STAND_IN_APPROVED` | `authorized` | — |
| `REVERSAL_PENDING`, `RECOVERY_HELD`, `SUPERVISOR_CASE_OPEN`, `COMPENSATION_IN_PROGRESS` | `processing` | — |
| `REVERSAL_CONFIRMED`, `REVERSAL_FAILED` | `failed` | — |
| `CLEARING_MISMATCH`, `ORPHAN_AUTHORIZATION`, `LEDGER_BREAK` | `captured` | — |
| `AUTHORIZATION_EXPIRING` | `authorized` / `partially_captured` (unchanged) | **Yes** — reauthorization window open |
| `REAUTHORIZATION_IN_FLIGHT` | unchanged | **Yes** — new authorization dispatched, old one still held |
| `RETRY_SCHEDULED` | `processing` | **Yes** — NSF / soft-decline managed retry |
| `CAPTURE_PENDING_SETTLEMENT_CHECK` | `captured` | **Yes** — capture submitted after expiry; misuse-of-authorization risk |

## 4. Shape

Abbreviated; the full schema is `PaymentIntent` in [`openapi/schemas/payment-intents.yaml`](../../openapi/schemas/payment-intents.yaml).

```jsonc
{
  "id": "pi_3Qx9...",
  "object": "payment_intent",
  "intent_version": 1,
  "livemode": false,
  "status": "partially_captured",
  "order_id": "ord_8Kd2...",              // null when the merchant has its own OMS
  "order_reference": null,                // the merchant's own order id, if no Order
  "amount": 11800, "currency": "USD",
  "amount_details": { "tax": 1000, "shipping": 800, "tip": 0, "surcharge": 0, "discount": 0,
                      "line_items_level3": true },
  "payment_method": { "id": "pm_...", "type": "card",
                      "card": { "brand": "visa", "funding": "credit", "last4": "4242", "country": "US",
                                "network_token": true } },
  "capture_method": "multi",              // automatic | manual | multi
  "confirmation": { "confirmed_at": "...", "channel": "web", "initiator": "customer",
                    "stored_credential": { "usage": "first", "reason": null } },
  "mandate": null,                        // mdt_...@version for MIT, ACH, BNPL, agents
  "session": "ses_...",
  "customer": "cus_...",
  "merchant_account": "acct_merchant_...",
  "on_behalf_of": null,                   // seller / sub-merchant when it is the settlement merchant
  "allocations": [ { "order_line_id": "li_1", "seller_id": "sel_A", "amount": 7000 },
                   { "order_line_id": "li_2", "seller_id": "sel_B", "amount": 4800 } ],

  "authorization": {
    "status": "active",                   // none | pending | active | expiring | expired | reversed | partially_reversed | superseded
    "type": "estimated",                  // final | estimated | pre_authorization | incremental_eligible
    "amount_authorized": 11800,
    "amount_capturable": 4800,
    "authorized_at": "2026-11-02T14:01:07Z",
    "expires_at": "2026-11-12T14:01:07Z",
    "expiry_basis": "visa.cit.standard",  // which rule produced expires_at
    "reauthorization_count": 0,
    "current_authorization_operation": "op_1",
    "history": [ { "operation": "op_1", "amount": 11800, "status": "active" } ]
  },
  "amount_captured": 7000,
  "amount_refunded": 0,
  "amount_reversed": 0,
  "amount_disputed": 0,
  "amount_charged_back": 0,
  "amount_net": 7000,                     // captured − refunded − charged back (before fees)
  "captures": { "count": 1, "final_capture_received": false, "next_sequence": 2 },

  "finality": { "status": "provisional", "final_at": null,
                "reversible_until": "2027-04-01T00:00:00Z",
                "reversal_mechanisms": ["refund", "chargeback"] },
  "funds": { "status": "pending", "settlement_date": "2026-11-04", "available_on": "2026-11-06",
             "payout": null },

  "last_result": { "outcome": "approved", "decided_by": "issuer", "reason": "approved",
                   "class": "success", "retryability": null },
  "next_action": null,
  "policies": { "on_authorization_expiry": "reauthorize",
                "reauthorization_mode": "reauth_then_reverse",
                "partial_authorization": "reject",
                "managed_retries": true },
  "cancellation_reason": null,
  "created_at": "...", "updated_at": "...",
  "metadata": {}
}
```

### 4.1 Authorization block

The authorization block is what most PSP APIs leave to the merchant's database. It answers, without a guide: *is there a hold, how much can I still capture, and when does it stop being safe to capture?*

- `expires_at` is computed from the **authorization validity rules** in [`config/authorization-validity.yaml`](../../config/authorization-validity.yaml) — network, CIT/MIT, MCC, authorization type, card-present or not. The platform never guesses: `expiry_basis` names the rule.
- `amount_capturable` = authorized − captured − reversed. It drops to zero on expiry; it never goes negative.
- `history[]` keeps every authorization the intent has held (original, incremental, reauthorization) with its network transaction id, so a capture can reference the right one and so the dispute evidence shows the chain.

### 4.2 Finality block (D86)

`finality` is projected from the financial state and the rail's declarations. It is how an ACH debit can be `captured` on acceptance (not `processing` for sixty days) while being honest that it can still be returned:

| Method | `finality.status` after capture | `reversible_until` | `reversal_mechanisms` |
| --- | --- | --- | --- |
| Card | `provisional` | Last dispute filing date (typically 120 days from processing or delivery; longer for some reasons) | `refund`, `chargeback` |
| ACH debit (consumer) | `provisional` | 2 banking days for administrative returns; 60 calendar days for unauthorized returns (R10/R11) | `refund`, `ach_return` |
| RTP / FedNow | `final` | — | `refund`, `return_request` (receiver may decline) |
| BNPL | `provisional` | Provider dispute window | `refund`, `provider_dispute` |

### 4.3 Canonical result and retryability

Every terminal-ish outcome carries one canonical result (PD-001 §16): `outcome`, `decided_by` (`issuer`, `authentication`, `policy`, `risk`, `screening`, `technical`, `provider`), a `reason` from one enumeration, a `class` (`success`, `soft`, `hard`, `technical`), and a `retryability` block:

```json
"retryability": {
  "retryable": true,
  "retry_after": "2026-11-15T09:00:00Z",
  "retry_window_ends_at": "2026-12-01T00:00:00Z",
  "conditions": ["same_credential_ok", "funds_signal_recommended"],
  "network_advice": { "source": "mastercard_mac", "code": "25", "meaning": "retry after 24 hours" },
  "attempts_remaining_under_network_rules": 14
}
```

Processor codes never reach merchants; the network advice is summarized because merchants and agents need it to stay inside retry rules.

## 5. Operations on the intent

| Call | Creates operation | Allowed in states |
| --- | --- | --- |
| `POST /v1/payment_intents` | — (intent) | — |
| `POST /v1/payment_intents/{id}/confirm` | `authorize` (or `charge` for automatic capture; `debit` for ACH) | `requires_action`, new, `failed` if retryable |
| `POST …/capture` | `capture` (`final_capture`, `sequence`, `fulfillment_group_id`) | `authorized`, `partially_captured` |
| `POST …/increment_authorization` | `incremental_authorization` | `authorized`, `partially_captured` (method + MCC must support it) |
| `POST …/reauthorize` | `reauthorization` (+ `reversal` per mode) | `authorized`, `partially_captured`, within the policy window |
| `POST …/reverse` | `partial_reversal` / `reversal` | `authorized`, `partially_captured` |
| `POST …/cancel` | `reversal` (void) | `requires_action`, `processing` (before dispatch), `authorized`, `failed` |
| `POST …/refunds` | `refund` | `captured`, `partially_captured`, `partially_refunded`, `disputed` (only for undisputed amount) |
| `POST …/amend` | — (new `intent_version`) | Before `captured`; amount changes may require `increment_authorization` |
| `GET …/operations`, `GET …/attempts` | — | Always |
| `GET …/decisions` | — ("why and why not") | Always |

## 6. Methods beyond card

The same object carries every method. What changes is which operations are legal (from the rail's declarations) and how `finality` reads.

| Method | Confirm does | Capture | Reverse / void | Refund | Dispute arrives as |
| --- | --- | --- | --- | --- | --- |
| Card | Authorization | Clearing (one or many) | Full or partial authorization reversal | Credit / refund authorization | Chargeback (Visa VCR, Mastercard, Amex, Discover) |
| ACH debit | Account validation (WEB debits), then submit debit entry | Automatic on acceptance (D86) | Cancel before submission only | Credit entry (or merchant-issued reversal within 5 banking days for duplicates/errors) | Unauthorized return (R05, R07, R10, R11, R29) |
| RTP / FedNow (request for payment) | RfP sent; payer approves; credit received | Automatic on receipt | — | Return credit | Return request |
| Open banking / pay by bank | Consent + payment initiation | On settlement | — | Refund via rail | Provider/rail complaint |
| BNPL | Provider authorization (redirect, `requires_action`) | Provider capture (supports partial/multiple) | Provider release | Provider refund (adjusts the buyer's plan) | Provider dispute (provider mediates) |
| Wallet | As the underlying funding credential (network token or bank) | As underlying | As underlying | As underlying | As underlying |
| Gift card / store credit | Reservation on the stored-value ledger | Redemption | Release | Re-credit | — |

## 7. What the merchant never has to do

- Link a decline, a step-up and a reroute: one intent, many attempts.
- Remember when an authorization expires or decide how to reauthorize: `authorization.expires_at` and `policies.on_authorization_expiry`.
- Poll after a timeout: unknown outcomes are owned by the recovery supervisor, and the intent reports `processing` until resolved.
- Count retries against network limits: `retryability.attempts_remaining_under_network_rules`.
- Work out whether money moved: `status`, `finality` and `funds` say so separately.

# 04 · Operations and Attempts — authorization, capture, refund and everything between

> An **operation** is one instruction the merchant (or the platform's policy) gave: *authorize this*, *capture that*, *refund this much*. An **attempt** is one dispatch of that instruction to one acquirer or rail. Every retry of an instruction shares its operation; every try is its own attempt.

ST-003 finding 2: today's API makes captures, refunds and verifications *siblings* joined by `parentTransactionId`, so lineage lives in the merchant's database. Here they are **children of the Payment Intent**, typed, with parents.

## 1. Operation types

| `type` | Parent | Money effect | Card | ACH | BNPL | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `verify` | — | None ($0 or network account verification) | ✓ | Account validation | — | Establishes stored-credential consent; feeds credential intelligence |
| `authorize` | — | Hold (promise) | ✓ | — | ✓ | First authorization on the intent |
| `incremental_authorization` | `authorize` / `reauthorization` | Increases hold | ✓ (eligible MCCs) | — | Provider-dependent | Same network transaction chain |
| `reauthorization` | Previous authorization | New hold for the remaining amount | ✓ | — | Provider re-auth | Supersedes the previous authorization; see lifecycle §4 |
| `partial_reversal` | An authorization | Reduces hold | ✓ | — | Provider release | Releases open-to-buy when lines are canceled or the final capture is smaller |
| `reversal` | An authorization | Releases hold fully | ✓ (void) | Cancel before submission | Provider cancel | Must be sent promptly when an authorization will not be used |
| `capture` | An authorization | Moves money (clearing) | ✓ multi-capture with sequence | — | Provider capture | `sequence`, `final_capture`, `fulfillment_group_id` |
| `charge` | — | Auth + capture in one | ✓ (sale / single message) | — | ✓ | Automatic capture |
| `debit` | — | Moves money | — | ✓ | — | ACH debit entry; `captured` on acceptance |
| `refund` | A capture / charge / debit | Returns money | ✓ (with refund authorization where required) | Credit entry | Provider refund | Many partial refunds per capture |
| `refund_reversal` | A refund | Cancels a pending refund | ✓ before submission | ✓ before submission | Provider-dependent | Rare; used for mistaken refunds |
| `return_request` | A credit received | Asks payer's bank to return | — | — | — | RTP/FedNow; receiver may decline |

Disputes are **not** operations: the merchant does not instruct them, the network does. They are their own resource ([07](#07-disputes)), linked to the capture they contest. Responding to a dispute is an action on the dispute.

## 2. Operation shape

```jsonc
{
  "id": "op_2",
  "object": "payment_operation",
  "payment_intent": "pi_3Qx9...",
  "intent_version": 1,
  "type": "capture",
  "parent_operation": "op_1",                       // the authorization it draws on
  "amount": 7000, "currency": "USD",
  "status": "succeeded",                            // pending | processing | requires_action | succeeded | failed | canceled
  "idempotency_key": "ship-ord_8Kd2-fg_1",
  "initiated_by": "merchant",                       // merchant | platform_policy | customer | agent | dispute_prevention | recovery
  "reason": "fulfillment",
  "capture": { "sequence": 1, "final_capture": false, "fulfillment_group_id": "fg_1",
               "line_allocations": [ { "order_line_id": "li_1", "amount": 7000 } ] },
  "attempts": ["att_3"],
  "result": { "outcome": "approved", "decided_by": "technical", "reason": "captured", "class": "success" },
  "external_references": [ { "type": "network_transaction_id", "value": "VISA-381234567890123", "scope": "visa" } ],
  "created_at": "...", "completed_at": "..."
}
```

Refund operations add:

```jsonc
"refund": {
  "reason": "returned_goods",          // requested_by_customer | returned_goods | price_adjustment | duplicate | fraudulent | dispute_prevention | order_canceled | goodwill
  "capture_operation": "op_2",         // which capture this refund draws on (multi-capture intents)
  "return_id": "rma_1",
  "line_allocations": [ { "order_line_id": "li_1", "quantity": 1, "amount": 6600, "tax": 600 } ],
  "destination": "original_method",    // original_method | store_credit | alternate_method
  "dispute_alert": null                // dpa_ if this refund resolves a pre-dispute alert
}
```

## 3. Attempt shape

Attempts are written only by the platform. Advanced clients read them; ordinary clients never need to.

```jsonc
{
  "id": "att_2",
  "object": "payment_attempt",
  "operation": "op_1",
  "payment_intent": "pi_3Qx9...",
  "sequence": 2,
  "origin": "processor_substitution",   // initial | step_up_auth | credential_substitution | processor_substitution |
                                        // network_substitution | enriched_retry | scheduled_retry | reauthorization |
                                        // recovery_inquiry | late_response
  "rail": "visa",                       // visa | mastercard | amex | discover | star | pulse | nyce | accel | ach |
                                        // same_day_ach | rtp | fednow | open_banking | bnpl:<provider> | stored_value
  "acquirer": "acq_B",
  "merchant_account_ref": "mid_B_1001",
  "credential": { "type": "network_token", "reference": "crd_...", "cryptogram": "present" },
  "authentication": { "method": "3ds2", "eci": "05", "liability_shift": true, "exemption": null,
                      "bound_from": "att_1" },
  "amount": 11800,
  "outcome": "approved",                // approved | partially_approved | declined | error | timeout | unknown
  "amount_approved": 11800,
  "result": { "outcome": "approved", "decided_by": "issuer", "reason": "approved", "class": "success" },
  "rail_state": "approved",
  "external_references": [ { "type": "network_transaction_id", "value": "...", "scope": "visa" },
                           { "type": "authorization_code", "value": "A1B2C3" } ],
  "exec_id": "exec_card_auth", "plan_version": 12, "decision_ref": "dec_...",
  "timings": { "dispatched_at": "...", "responded_at": "...", "platform_latency_ms": 31, "network_latency_ms": 412 },
  "created_at": "..."
}
```

`origin` is how the merchant (and the evidence record) sees *why* an attempt exists. `exec_id`, `plan_version` and `decision_ref` say *which logic* produced it and *what else was possible* (`GET /v1/payment_intents/{id}/decisions`).

## 4. Rules the platform enforces

1. **One open authorization operation at a time per intent** (except during `reauth_then_reverse`, where the superseded hold coexists until its reversal is confirmed).
2. **No second acquirer while the first outcome is unknown** unless reversal advice to the first has been sent and the plan's recovery budget allows it (ST-003 §29). Duplicate-authorization detection is the backstop, not the control.
3. **Captures draw on a specific authorization.** A capture after a reauthorization references the new authorization's network transaction id; a capture after expiry without reauthorization is blocked by default (`capture_after_expiry: block`) because it invites misuse-of-authorization fees and "no authorization" chargebacks.
4. **Σ captures ≤ Σ live authorizations + tolerance.** Tolerance comes from network rules for the MCC (tips) and from `overcapture` entitlement.
5. **Σ refunds per capture ≤ that capture's amount − amount charged back on it.** Refunds on an amount under open dispute are rejected (`refund_blocked_by_dispute`) — refunding and losing the chargeback pays the customer twice.
6. **A final capture triggers a partial reversal of any uncaptured remainder** (unless the rail releases it implicitly), so the cardholder's open-to-buy is restored promptly.
7. **Reversal before refund.** Canceling an uncaptured amount is a reversal, never a refund.
8. **Every mutating operation carries an idempotency key.** Same key + same body returns the original operation; same key + different body is `idempotency_conflict`.
9. **Operations are append-only.** A mistaken capture is corrected by a refund, not by editing the capture.

## 5. Status mapping from operations to the intent

| Operation event | Intent status after |
| --- | --- |
| `authorize` approved, manual/multi capture | `authorized` |
| `authorize` partially approved, `partial_authorization: accept…` | `authorized` with `amount_authorized < amount`; order goes `partially_authorized` |
| `authorize` declined, not retryable | `failed` |
| `authorize` timeout after dispatch | `processing` (owned recovery) |
| `charge` approved / `debit` accepted | `captured` |
| `capture` succeeded, `final_capture: false`, remainder > 0 | `partially_captured` |
| `capture` succeeded, final or nothing remaining | `captured` |
| `reversal` succeeded with nothing captured | `canceled` |
| `refund` succeeded, Σ refunds \< captured | `partially_refunded` |
| `refund` succeeded, Σ refunds = captured | `refunded` |
| `refund` failed (closed account) | Unchanged; refund `failed` with `fallback_required`; order notified |

## 6. Reading the lineage

```
pi_3Qx9  $118.00  captured → partially_refunded
├─ op_1  authorize            $118.00  succeeded
│   ├─ att_1  initial               visa · acq_A  declined (soft: issuer_unavailable)
│   └─ att_2  processor_substitution visa · acq_B approved   NTI 381234567890123
├─ op_2  capture  seq 1        $70.00  succeeded   fg_1 (seller A)
│   └─ att_3                         acq_B         approved
├─ op_3  capture  seq 2 final  $48.00  succeeded   fg_2 (seller B)
│   └─ att_4                         acq_B         approved
└─ op_4  refund   of op_3      $44.00  succeeded   rma_1, li_2 × 1 + tax
    └─ att_5                         acq_B         approved (refund authorization)
```

That tree is what `GET /v1/payment_intents/{id}?expand[]=operations.attempts` returns, and what the MCP tool `payment_intents_get_lineage` renders for an agent.

# 05 · The full payment lifecycle, from a Payment Intent's point of view

> This is the logical view asked for: authorization → expiry → reauthorization (or reversal then reauthorization) → single or multiple captures → single or multiple partial refunds → pre-dispute → dispute → disposition — expressed as operations and attempts on **one** Payment Intent, with the four state models kept apart, and then reflected onto the order (next chapter).

Read it in order the first time. Each section has: the **situation**, the **mechanics** (what operations and attempts the platform creates), the **states** (payment / authorization / financial), and the **rules** (network, rail and platform) that bound it.

Network rule values quoted here are defaults carried in [`config/`](../../config) and **must be confirmed against the current Visa Core Rules, Mastercard Transaction Processing Rules, Amex/Discover operating regulations and Nacha Operating Rules before production**. They change at least twice a year.

---

## 0. The whole picture on one page

```mermaid
flowchart TD
  C[Create intent] --> CF{Confirm}
  CF -->|needs 3DS / redirect / consent| RA[requires_action]
  RA --> P
  CF --> P[processing<br/>attempts, retries, recovery]
  P -->|declined, not retryable| F[failed]
  P -->|approved, manual or multi| AU[authorized<br/>hold, expires_at]
  P -->|approved, automatic| CAP[captured]
  AU -->|incremental| AU
  AU -->|expiring| RE{Reauthorize?}
  RE -->|reauth then reverse| AU
  RE -->|reverse then reauth| AU
  RE -->|not permitted / declined| EX[canceled: authorization_expired<br/>or remainder released]
  AU -->|void| CN[canceled]
  AU -->|partial capture seq n| PC[partially_captured]
  PC -->|capture seq n+1| PC
  PC -->|final capture + release remainder| CAP
  AU -->|final capture| CAP
  CAP -->|partial refund| PR[partially_refunded]
  PR -->|partial refund| PR
  PR -->|last refund| RF[refunded]
  CAP -->|full refund| RF
  CAP -. pre-dispute alert .-> AL[alert → refund or decline]
  AL -.-> PR
  CAP -->|chargeback| D[disputed]
  PR -->|chargeback| D
  D -->|won| CAP
  D -->|lost| DL[disputed · lost]
```

Underneath that diagram, four clocks run independently:

| Clock | Starts | Ends | Configured in |
| --- | --- | --- | --- |
| Authorization validity | Authorization approved | `authorization.expires_at` | `authorization-validity.yaml` |
| Capture / clearing deadline | Authorization | Network clearing deadline (after which late-presentment rules apply) | `authorization-validity.yaml` |
| Refund eligibility | Capture | Merchant policy (return window) — networks do not cap refund age, but refunds to closed accounts fail | `payment-lifecycle-policy.yaml → refunds` |
| Dispute window | Processing (or expected delivery) date | Network filing limit (typically 120 days; up to 540 days for some reasons) | `dispute-policy.yaml` |
| ACH return window | Settlement | 2 banking days (most returns); 60 calendar days (unauthorized consumer) | `rails.yaml` |

---

## 1. Authorization

### Situation

A buyer checks out. The order's collection plan says *authorize now, capture on fulfillment*.

### Mechanics

1. `POST /v1/payment_intents` (or the order creates it) → intent with `capture_method: manual | multi`.
2. `POST …/confirm` → operation `op_1 type=authorize`.
3. The execution plan runs: screening ∥ constraint binding (mandate) ∥ credential resolution → risk → **joint credential × acquirer decision** → authentication (after the acquirer is known, so liability binds to the right MID) → enrichment → dispatch (attempt `att_1`).
4. If the issuer soft-declines and the attempt strategy allows it: another attempt on the same operation (`origin: processor_substitution`, `credential_substitution`, `step_up_auth`, …). If a step-up is needed, the intent goes `requires_action`; on completion the authentication result binds to the **intent** and is reused by every later attempt.

### Authorization types

| `authorization.type` | When | Network notes |
| --- | --- | --- |
| `final` | Amount is known and will be captured within days (digital goods, most retail) | Lower interchange on some programmes; must capture the exact amount; validity is short |
| `estimated` / `pre_authorization` | Amount may change (split shipments, tips, hospitality, fuel, grocery substitution) | Enables incremental authorizations and longer validity in eligible MCCs |
| `incremental_eligible` | Hospitality, car rental, transit, bar tabs | Incrementals chain to the original network transaction id |

### Partial authorization (the gap ST-003 §07 names)

An issuer may approve less than requested (prepaid and debit cards especially). `attempt.outcome = partially_approved`, `amount_approved < amount`.

| `policies.partial_authorization` | Platform behaviour | Order reflection |
| --- | --- | --- |
| `reject` (default for e-retail) | Immediately reverse the partial approval; operation `failed` with reason `partial_authorization_rejected` | `payment_status: unpaid`; customer asked for another method |
| `accept_and_collect_remainder` (retail, QSR split tender) | Intent `authorized` with `amount_authorized < amount`; `next_action: collect_remainder` | Order `partially_authorized`; POS prompts for a second tender, which becomes a second intent |
| `accept_and_reduce` (only with customer consent, e.g. gift-card balance) | Amend intent to the approved amount (`intent_version + 1`) | Order lines reduced or balance due increases |

### States after authorization

| Payment | Authorization | Financial |
| --- | --- | --- |
| `authorized` | `active`, `amount_capturable = amount_authorized` | `none` (no ledger movement; an *authorized* projection only) |

---

## 2. Incremental authorization

### Situation

A bar tab grows; a hotel stay is extended; a grocery order's substitution costs more.

### Mechanics

`POST …/increment_authorization {amount: 2500}` → operation `incremental_authorization`, parent = current authorization. Approved → `amount_authorized += 2500`, `amount_capturable += 2500`. Most networks **reset or extend validity** on an approved incremental in eligible MCCs; `expires_at` is recomputed from the rule named in `expiry_basis`.

If the MCC or the issuer does not support incrementals, the platform returns `incremental_not_supported` and the caller (or the order's policy) chooses: capture within tolerance, or create a second intent for the difference.

---

## 3. Authorization expiry

### Situation

The order is backordered. The authorization approved on day 0 will expire before the goods ship.

### Validity defaults (verify before production)

| Network | Authorization | Default validity |
| --- | --- | --- |
| Visa | Customer-initiated, standard | 10 calendar days |
| Visa | Merchant-initiated | 5 calendar days |
| Visa | Estimated / incremental — lodging, car rental, cruise | 31 days |
| Visa | Extended authorization (where available, fee applies) | Up to 30 days |
| Mastercard | Final / undefined | 7 calendar days |
| Mastercard | Pre-authorization | 30 calendar days |
| Amex | Standard | 7 days (longer for certain travel/lodging) |
| Discover | Standard | 10 days (30 for some T&E) |
| BNPL | Provider-specific | Typically 7–30 days (e.g. many providers \~28 days) — contract value |

Capturing after expiry is not impossible — the network may still clear it — but it exposes the merchant to misuse-of-authorization / processing-integrity fees, to "no authorization" and "late presentment" chargebacks, and the issuer may have already released the hold (so the cardholder's funds may be gone). That is why the platform's default is **reauthorize before expiry or block the capture**.

### The expiry timeline the platform runs

```
t0 ───────────── authorized ─────────────── t_exp − lead ──── t_exp
                                                 │               │
                                  AUTHORIZATION_EXPIRING          │
                                  webhook: payment_intent.authorization_expiring
                                  policy evaluated ───────────────┤
                                                                  └─ expired if nothing happened
```

`lead` comes from `authorization-validity.yaml → defaults.expiring_lead_time` (default 24h, or 48h for MIT on weekends). At `t_exp − lead` the platform evaluates `policies.on_authorization_expiry`:

| Policy | Meaning | Requires |
| --- | --- | --- |
| `reauthorize` | Platform reauthorizes the capturable remainder automatically | Stored-credential consent (CIT with `stored_credential.usage=first` or a mandate); method supports MIT; amount ≤ original (or within an approved amendment) |
| `notify` | Webhook only; merchant decides (call `/reauthorize`, capture now, or let it expire) | — |
| `cancel` | Let it expire; on expiry, intent `canceled` (`authorization_expired`) if nothing captured; else remainder released | — |
| `capture_available` | Capture what is fulfilled now (non-final), reauthorize the rest | Multi-capture |

---

## 4. Reauthorization — two modes, and why both exist

A reauthorization is a **new authorization operation on the same intent** for the amount still to be captured. It is an execution change, not an intent change (A1): the purchase, the amount owed and the customer's consent are the same.

### Mode A · `reauth_then_reverse` (default)

```mermaid
sequenceDiagram
  participant PI as Payment Intent
  participant Net as Network / issuer
  PI->>Net: op_5 reauthorization $48 (MIT, reason=reauthorization, ref NTI of op_1)
  Net-->>PI: approved (new NTI)
  Note over PI: authorization.history: op_1 superseded, op_5 active
  PI->>Net: op_6 reversal of op_1 remaining hold ($48)
  Net-->>PI: reversal confirmed
```

- **Pro:** there is never a moment without a valid hold; if the reauthorization is declined, the original authorization is still live until `t_exp` and the merchant can capture what it can.
- **Con:** for a short period the cardholder may see two holds (bad for debit and prepaid cards and for customer-service calls).
- **Used when:** credit cards; high-value goods; `lead` time comfortable.

### Mode B · `reverse_then_reauth`

```mermaid
sequenceDiagram
  participant PI as Payment Intent
  participant Net as Network / issuer
  PI->>Net: op_5 reversal of op_1 remaining hold
  Net-->>PI: reversal confirmed
  PI->>Net: op_6 reauthorization $48 (MIT)
  alt approved
    Net-->>PI: approved
  else declined (e.g. NSF on debit)
    Net-->>PI: declined
    Note over PI: no hold at all → policy: retry schedule or notify
  end
```

- **Pro:** never double-holds open-to-buy — important for **debit and prepaid** where a duplicate hold can cause an NSF on the reauthorization itself.
- **Con:** if the reauthorization fails there is no hold left.
- **Used when:** `card.funding ∈ {debit, prepaid}`; or the original authorization has already expired (nothing to protect).

The platform chooses the mode per intent from `reauthorization_mode`, which defaults to `auto` = Mode B for debit/prepaid, Mode A otherwise. The choice is a decision point with a decision record (so the policy can be improved by experiment, never by guesswork).

### Network mechanics carried on the reauthorization attempt

- Merchant-initiated indicators (stored credential, `reason: reauthorization` / "resubmission" where applicable), and the **original network transaction id** so the issuer links the chain.
- No 3DS challenge: the customer is not present; the original authentication remains evidence on the intent.
- If the issuer declines with a soft code, the attempt strategy may retry within network retry rules; if hard, the intent follows the policy (`notify` → order `payment_exception`).

### States across a reauthorization

| Moment | Payment | Authorization | Order |
| --- | --- | --- | --- |
| Before | `authorized` | `active`, expires in 1 day | `confirmed`, `payment_status: authorized` |
| Reauth in flight (Mode A) | `authorized` | `expiring`; `history`: op_1 active, op_5 pending | unchanged |
| Reauth approved, old reversed | `authorized` | `active` (op_5), `reauthorization_count: 1`, new `expires_at` | unchanged; timeline entry `payment.reauthorized` |
| Reauth declined (Mode A), before t_exp | `authorized` | `expiring` (op_1 still live) | `payment_exception` raised; merchant may capture now |
| Reauth declined (Mode B) | `authorized` with `amount_capturable: 0` → after policy: `canceled` (`authorization_expired`) if nothing captured | `reversed` | `payment_status: payment_exception`; collection plan may create a new intent (customer re-engagement) |

### Partial-shipment reauthorization (Visa split-shipment pattern)

With multi-capture, the first shipment is captured inside validity; the remaining shipments ship after expiry. The platform reauthorizes **only the remainder** (`amount_capturable` at that point), referencing the original chain, and subsequent captures reference the reauthorization.

---

## 5. Reversal (void) and partial reversal

| Situation | Operation | Intent after |
| --- | --- | --- |
| Order canceled before any capture | `reversal` (full) | `canceled` (`order_canceled` / `requested_by_customer`) |
| A line canceled before fulfillment, `release_on_cancel: immediate` | `partial_reversal` for the line's allocated amount | Unchanged state; `amount_capturable` reduced |
| Final capture for less than authorized | Automatic `partial_reversal` of the remainder | `captured` |
| Fraud review rejects an authorized order | `reversal` | `canceled` (`fraudulent`) |
| Authorization obtained twice (late response after recovery) | `reversal` of the duplicate (recovery-initiated) | Unchanged; recovery case closed |

Prompt reversal matters: networks expect a reversal soon after the merchant knows an authorization will not be used (Visa expects within 24 hours of the decision for many cases), and debit cardholders feel unreleased holds immediately.

**ACH has no reversal after submission.** A canceled ACH debit after submission becomes a refund (credit entry) once accepted. The rail's declarations make the API return `operation_not_supported_on_rail` rather than pretending.

---

## 6. Capture — single, multiple, final

### Single capture

`POST …/capture {amount}` with `final_capture` defaulting to `true`. Amount ≤ `amount_capturable` (+ tolerance). Remainder released by partial reversal. Intent → `captured`.

### Multi-capture (split shipments, marketplace sellers shipping separately)

```
authorize $118.00 ─┬─ capture seq 1  $70.00  (fg_1, seller A)           → partially_captured, capturable $48
                   └─ capture seq 2  $48.00  final (fg_2, seller B)     → captured, capturable $0
```

Each capture carries `sequence`, `final_capture`, the fulfillment group and line allocations. On card, the platform sets the network multiple-clearing indicators (sequence number / count where the network requires it). Rules:

- Each capture is its own clearing record and its own **dispute target** (a dispute names one cleared transaction).
- A non-final capture never releases anything; a final capture always releases the remainder.
- Captures may arrive out of shipment order; `sequence` is assigned by the platform at submission.
- A capture after the authorization expired is blocked by default (§3); with `capture_after_expiry: allow_with_reauthorization`, the platform inserts a reauthorization first.

### Capture with tip or overcapture

Table-service restaurants and similar MCCs may capture above the authorized amount within network tolerance (commonly up to 20% for tips; verify per network and MCC). Above tolerance, the platform performs an incremental authorization first, or rejects with `amount_exceeds_tolerance`.

### Capture failures

A capture can fail technically (acquirer unavailable) — the platform retries the same operation (new attempt); the merchant sees `processing`. A capture rejected by the acquirer for an expired or reversed authorization returns `authorization_not_capturable` and the order gets `payment_exception`.

### Financial state after capture

| Event | Acquiring ledger | Funds |
| --- | --- | --- |
| Capture submitted | Dr scheme receivable / Cr merchant payable (pending) | `receivable` |
| Clearing confirmed, fees estimated | Interchange and scheme fee estimates | `receivable` |
| Settlement from acquirer/network | Dr settlement cash / Cr scheme receivable | `pending` |
| Availability date (payout schedule, reserves) | Merchant payable PENDING → AVAILABLE (or RESERVED) | `available` / `reserved` |
| Payout | Dr merchant payable / Cr cash | `paid_out` |

---

## 7. Refunds — single, multiple, partial

### Mechanics

`POST /v1/payment_intents/{id}/refunds {amount, reason, capture?, line_allocations?, destination?}` → operation `refund`.

- **Which capture?** For multi-capture intents, refunds draw on a specific capture (each capture is its own cleared transaction). If not specified, the platform allocates by the order's lines (a returned line's capture) else LIFO.
- **How many?** Unlimited partial refunds per capture, while Σ refunds on that capture ≤ capture amount − amount charged back on it.
- **Card refunds** are sent as refund (credit) transactions; where the network requires an online refund authorization, the attempt carries it and can be **declined** (closed account, card reissued with no updater link). A declined refund is `failed` with `fallback_required: true`, and the order's refund plan chooses an alternate destination (store credit, bank transfer to the customer) — never silently.
- **ACH refunds** are credit entries; they can be returned (account closed, R02) → refund `failed` → fallback.
- **BNPL refunds** go to the provider, which adjusts the buyer's plan; the merchant's settlement from the provider is reduced.
- **Before capture there is no refund** — the API turns a "refund" of an uncaptured intent into a reversal and says so (`converted_to_reversal`).

### States

| Σ refunded | Intent |
| --- | --- |
| 0 \< Σ \< captured | `partially_refunded` |
| Σ = captured (all captures fully refunded) | `refunded` |

`partially_captured` intents can also be refunded (a refund of the first shipment while the second is unshipped): the intent becomes `partially_refunded`, while `authorization.amount_capturable` still shows what can be captured. A later capture returns the status to the capture-derived value only if nothing has been refunded — refunds are sticky in the status, and the amounts say the rest.

### Refund versus dispute interplay

| Situation | Rule |
| --- | --- |
| Refund issued, then a chargeback for the same amount arrives | Dispute auto-response with "credit already processed" evidence (refund ARN and date); usually won/reversed by issuer |
| Dispute open, merchant tries to refund the disputed amount | Blocked: `refund_blocked_by_dispute`. Accept the dispute instead (same money, no double loss) |
| Pre-dispute alert (Ethoca/CDRN) received, merchant refunds | Refund operation with `reason: dispute_prevention`, linked to the alert; the alert is closed as `refunded`; most alert programmes then stop the chargeback |
| RDR (Visa Rapid Dispute Resolution) rule matched | The issuer's dispute is auto-resolved in the merchant's favour *for the issuer* by crediting the cardholder: platform records a refund-equivalent `dispute_prevention` credit — not a chargeback — and the intent goes `partially_refunded`/`refunded` |

---

## 8. Pre-dispute

Before a chargeback exists, five kinds of signals may arrive. Each becomes a **dispute alert** (`dpa_`) on the intent; none changes the intent's status by itself.

| Source | What it is | Platform action options | Deadline |
| --- | --- | --- | --- |
| Ethoca Alerts (Mastercard) | Issuer reports confirmed fraud or a customer dispute in progress | Refund to stop chargeback; cancel future shipments/subscriptions | Short (typically 24–72h) |
| Verifi CDRN (Visa) | Dispute notification before it becomes a chargeback | Refund or let it proceed | \~72h |
| Visa RDR (Rapid Dispute Resolution) | Merchant-defined rules auto-accept a dispute before it is filed | Rules decide automatically (e.g. amount ≤ $25, reason "not received" where tracking absent) | Real-time |
| Visa Order Insight / Mastercard Consumer Clarity | Issuer queries transaction details while the cardholder is on the phone | Return order details (line items, delivery, receipts) to deflect | Real-time |
| Retrieval request / inquiry (Amex, Discover; Visa RFI) | Issuer asks for a copy of the transaction record | Respond with evidence; non-response often becomes a chargeback | Days |

The **dispute-prevention policy** ([`config/dispute-policy.yaml`](../../config/dispute-policy.yaml)) decides auto-refund vs. respond vs. ignore, per reason, amount, customer value, and — in a marketplace — per seller. Auto-refunds created this way are ordinary refund operations (`initiated_by: dispute_prevention`), so they hit the same line allocations and seller ledgers.

---

## 9. Disputes

### Lifecycle

```mermaid
stateDiagram-v2
  [*] --> inquiry: retrieval / inquiry (optional)
  inquiry --> needs_response: escalates to chargeback
  inquiry --> closed_no_dispute: answered, no chargeback
  [*] --> needs_response: chargeback received (funds withdrawn)
  needs_response --> under_review: evidence submitted (representment / pre-arb response)
  needs_response --> lost: accepted by merchant, or deadline missed
  under_review --> won: issuer accepts representment
  under_review --> pre_arbitration: issuer escalates
  pre_arbitration --> lost: merchant accepts
  pre_arbitration --> arbitration: merchant declines, network rules
  pre_arbitration --> won: issuer withdraws
  arbitration --> won
  arbitration --> lost
  won --> [*]
  lost --> [*]
```

| Network flow | Stages | Merchant response window (default, verify) |
| --- | --- | --- |
| Visa (VCR) — *allocation* (fraud, authorization) | Dispute → pre-arbitration (merchant initiates, with e.g. Compelling Evidence 3.0) → arbitration | \~30 days to respond |
| Visa (VCR) — *collaboration* (processing errors, consumer disputes) | Dispute → dispute response (representment) → pre-arbitration → arbitration | \~30 days |
| Mastercard | First chargeback → second presentment → pre-arbitration → arbitration | \~45 days for second presentment |
| Amex | Inquiry → chargeback → (representment) | \~20 days |
| Discover | Inquiry → chargeback → representment → arbitration | \~30 days |
| ACH | Unauthorized return (R05/R07/R10/R11/R29) — **no representment on the rail**; recovery is a new debit with fresh authorization, or collections | — |
| BNPL | Provider-mediated dispute; provider pauses the buyer's payments and asks merchant for evidence | Provider SLA |

### What the intent does

| Dispute event | Intent status | Amounts | Financial |
| --- | --- | --- | --- |
| Chargeback received | `disputed` | `amount_disputed += x` | Acquiring ledger: Dr dispute receivable / Cr cash (funds withdrawn) + dispute fee |
| Evidence submitted | `disputed` | — | — |
| Won | Back to prior state (`captured` / `partially_refunded`) | `amount_disputed -= x` | Funds reinstated |
| Lost / accepted | `disputed` (terminal for that dispute) | `amount_charged_back += x` | Loss written to the liable party (merchant, or per marketplace rule) |
| Pre-arbitration lost after a won representment | `disputed` again, then lost | as above | Second debit; arbitration fee if escalated |

### Liability inputs the platform already holds

- **Authentication**: 3DS with liability shift on the attempt → fraud reasons (Visa 10.4 / Mastercard 4837) are typically auto-defensible.
- **Compelling Evidence 3.0** (Visa 10.4): two prior undisputed transactions on the same credential, 120–365 days old, matching device/IP plus another identifier — the platform can assemble this from the credential and order history automatically.
- **Delivery evidence**: shipment tracking and proof of delivery on the order's fulfillment groups (for "not received").
- **Refund evidence**: refund operations with ARNs (for "credit not processed").
- **Agent evidence**: the purchase evidence record with the mandate version and authority record (for agentic purchases).

### Monitoring programmes

Dispute and fraud ratios are tracked per merchant, per seller and per sub-merchant against network monitoring thresholds (Visa VAMP, Mastercard ECM/EFM) in `dispute-policy.yaml`. Breaches raise platform alerts and, in marketplaces, can trigger seller-level reserves.

---

## 10. Everything at once: one intent through its life

A marketplace order of $118.00 paid by Visa credit, two sellers, two shipments, a backorder, a return and a dispute.

| Day | Event | Operation / attempt | Payment | Authorization | Financial | Order |
| --- | --- | --- | --- | --- | --- | --- |
| 0 | Checkout, 3DS frictionless | op_1 authorize $118 · att_1 acq A soft decline · att_2 acq B approved | `authorized` | active $118, exp day 10 | — | `confirmed`, `authorized` |
| 1 | Seller A ships | op_2 capture seq 1 $70 | `partially_captured` | capturable $48 | receivable $70 | `in_progress`, `partially_collected` |
| 3 | Settlement of $70 | — | — | — | pending → available day 5 | `settlement: discharging` |
| 9 | Seller B backordered; expiry lead time reached | op_3 reauthorization $48 (MIT, ref NTI) approved; op_4 reversal of op_1 remaining $48 | `partially_captured` | active $48 (op_3), exp day 14 (MIT validity) | — | timeline: `payment.reauthorized` |
| 12 | Seller B ships | op_5 capture seq 2 final $48 | `captured` | capturable 0 | receivable $48 | `completed`, `collected` |
| 20 | Customer returns seller B's item | op_6 refund $44 of op_5 (item $40 + tax $4) | `partially_refunded` | — | refund payable | `partially_returned`, `partially_refunded` |
| 40 | Ethoca alert on seller A's capture — rule says respond, not refund | dpa_1 `declined_by_rule` | unchanged | — | — | `dispute_status: alerted` |
| 45 | Chargeback 13.1 "not received" on op_2 $70 | dp_1 `needs_response` | `disputed` | — | $70 withdrawn + $15 fee | `dispute_status: open`; seller A payout held per rule |
| 46 | Platform auto-submits tracking + proof of delivery | dp_1 `under_review` | `disputed` | — | — | — |
| 70 | Issuer accepts representment | dp_1 `won` | `partially_refunded` (restored) | — | $70 reinstated | `dispute_status: won`; seller A hold released |
| 150 | Dispute window closes | — | — | — | — | `closed` |

The intent's id never changed; the merchant handled two webhooks it cared about (`payment_intent.captured`, `payment_intent.dispute.closed`) and the platform did the rest.

---

## 11. Methods other than card — the same skeleton

### ACH debit (e.g. subscription box paid by bank)

| Day | Event | Payment | Finality | Notes |
| --- | --- | --- | --- | --- |
| 0 | Confirm; account validated (WEB debit rule) | `processing` | — | Validation via micro-deposit, instant verification or a validation service |
| 0 | Debit entry accepted by ODFI | `captured` (D86) | `provisional`, reversible until day 60 (unauthorized) | Funds `receivable` |
| 2 | Settlement | `captured` | `provisional` | Funds `pending`, held per ACH risk policy |
| 3 | R01 return (NSF) | `failed` with `retryability: retryable, max 2 re-presentments in 180 days` | — | **This is NSF, not a dispute** — see [10 · NSF signals](#10-nsf-signals-and-retries) |
| 5 | Re-presented (`origin: scheduled_retry`) after funds signal | `processing` → `captured` | `provisional` | Same intent, new operation |
| 40 | R10 return (customer says unauthorized) | `disputed` (lost on arrival — no representment on ACH) | — | Merchant may pursue with a new authorization |
| 62 | Return window closed | `captured` | `final` | — |

### BNPL

| Event | Payment | Notes |
| --- | --- | --- |
| Confirm → redirect to provider | `requires_action` | Buyer approves the plan |
| Provider approves | `authorized` | Provider holds the authorization; validity per provider contract |
| Capture per shipment | `partially_captured` → `captured` | Provider supports multiple partial captures; the merchant is paid by the provider (net of its fee) on the provider's schedule |
| Authorization nearing expiry | Provider extension call (`reauthorization` op on rail `bnpl:<provider>`) if supported; else notify | No MIT reauth with a card network; the provider's API is the rail |
| Refund | `partially_refunded` | Provider adjusts the buyer's plan; merchant settlement reduced |
| Buyer disputes | `disputed` | Provider-mediated; evidence submitted through the provider adapter; buyer payments paused |

### RTP / FedNow (request for payment)

`requires_action` (payer approves RfP) → `captured` and `final` at once. No authorization, no reversal; refunds are new credits; a "dispute" is a return request the merchant may honour or decline — the platform models it as a dispute with `network_flow: instant_return_request`.

---

## 12. What an implementer must never do (the failure list)

1. Retry an authorization at a second acquirer while the first outcome is unknown without reversal advice — duplicate holds.
2. Capture after expiry silently — fees and "no authorization" chargebacks.
3. Refund an amount under open dispute — double loss.
4. Treat an ACH acceptance as final — 60-day unauthorized returns.
5. Treat a pre-dispute alert as a dispute in the intent status — it is not one, and most never become one.
6. Re-present an ACH NSF more than twice, or retry a Mastercard MAC 03 / Visa category-1 decline — network/Nacha violations.
7. Reauthorize without stored-credential consent — the reauthorization is an MIT and must be permitted by the original agreement.
8. Infer the intent's status from the ledger, or the ledger from the status — four state models, kept apart.

# 06 · How the payment lifecycle reflects on the order

> The order never reads a processor code and never decides how to retry. It subscribes to its Payment Intents' events and projects them onto its own five status fields, its timeline and its commerce ledger — deterministically, so the same events always produce the same order.

## 1. The projection rule

The order's `payment_status`, `settlement_status` and `dispute_status` are **pure functions** of:

1. the order's balance due (total − canceled lines − non-PSP tenders),
2. the set of Payment Intents on the order and their allocations,
3. each intent's amounts (`amount_authorized` live, `amount_captured`, `amount_refunded`, `amount_charged_back`), `status`, `funds.status` and open disputes.

`status` and `fulfillment_status` are driven by fulfillment and staff actions, but **payment events can move them** in four cases: placement (pending → confirmed), payment exceptions (→ on_hold), cancellation through payment failure, and closure (dispute window elapsed).

The reference implementation of the projection is [`reference/order-projection.ts`](../../reference/order-projection.ts), with tests for every row below.

```
payment_status =
  if Σ refunded > 0 and Σ refunded = Σ captured and Σ captured > 0          → refunded
  elif Σ refunded > 0                                                         → partially_refunded
  elif uncovered_balance > 0 and an exception is open                         → payment_exception
  elif Σ captured ≥ balance_due and balance_due > 0                           → collected
  elif Σ captured > 0                                                         → partially_collected
  elif Σ live capturable ≥ balance_due                                        → authorized
  elif Σ live capturable > 0                                                  → partially_authorized
  elif any intent requires_action                                             → requires_action
  else                                                                        → unpaid
```

## 2. The reflection matrix

Each row: a Payment Intent event → what the order does. "Policy" refers to the collection plan.

### 2.1 Authorization phase

| Intent event | Order `status` | `payment_status` | Other effects |
| --- | --- | --- | --- |
| `payment_intent.requires_action` | `pending` (or stays) | `requires_action` | Checkout surfaces the action; inventory hold extended to the action's expiry |
| `payment_intent.processing` | unchanged | unchanged | Nothing for the merchant to do; UI shows "processing" |
| `payment_intent.authorized` (covers balance) | `pending → confirmed` | `authorized` | Inventory hold converted to allocation; kitchen ticket fired (QSR); seller orders released to sellers |
| `payment_intent.authorized` partial (`partial_authorization: accept`) | stays `pending` | `partially_authorized` | POS/checkout prompts for next tender; new intent for the remainder |
| `payment_intent.payment_failed` retryable | stays `pending` | `unpaid` | Checkout offers retry or another method; order hold continues until `pending_expires_at` |
| `payment_intent.payment_failed` not retryable, no other tender | `pending → canceled` after hold expires (or `expired`) | `unpaid` | Inventory released |
| Risk review (intent `processing` with `review` next action) | `on_hold` | unchanged | Fulfillment blocked until release |
| `payment_intent.amount_increased` (incremental) | unchanged | recomputed | Amendment recorded on order version |

### 2.2 Authorization expiry and reauthorization

| Intent event | Order `status` | `payment_status` | Other effects |
| --- | --- | --- | --- |
| `payment_intent.authorization_expiring` (policy `notify`) | unchanged | unchanged | `order.payment_attention_required`; merchant may ship now, reauthorize, or cancel lines |
| `payment_intent.reauthorized` | unchanged | unchanged (`authorized` / `partially_collected`) | Timeline entry with both authorizations; nothing else — the purchase did not change |
| `payment_intent.reauthorization_failed` (old hold still live) | unchanged | unchanged | `order.payment_attention_required` with deadline = old `expires_at` |
| `payment_intent.authorization_expired`, remainder not covered | `confirmed/in_progress → on_hold` | `payment_exception` | Unfulfilled lines blocked; collection plan step `collect_new_payment` may email a pay link, or create an MIT intent if a mandate exists; `fulfillment` told not to ship |
| `payment_intent.canceled` (`authorization_expired`, nothing captured) | `on_hold` → `canceled` if the plan says `cancel_order_lines` | `unpaid` | Inventory released; seller orders canceled |

### 2.3 Capture phase

| Intent event | Order `status` | `payment_status` | Other effects |
| --- | --- | --- | --- |
| `payment_intent.partially_captured` | `in_progress` | `partially_collected` | Commerce ledger: seller pending balance credited for the captured lines; tax liability recognized for those lines |
| `payment_intent.captured` (covers balance) | `in_progress → completed` when all lines fulfilled | `collected` | `settlement_status: discharging` |
| `payment_intent.capture_failed` | `on_hold` | `payment_exception` | Fulfillment told the goods shipped without collection (exception queue) |
| `payment_intent.authorization_released` (final capture smaller) | unchanged | recomputed | Canceled lines' allocations released |
| Funds `available` for all captures, all seller payouts sent | unchanged | unchanged | `settlement_status: settled` |

### 2.4 Refund phase

| Intent event | Order | `payment_status` | Other effects |
| --- | --- | --- | --- |
| `payment_intent.refund.created` (pending) | `return.refund_status: pending` | unchanged | — |
| `payment_intent.refund.succeeded` partial | `fulfillment_status: partially_returned` (if a return) | `partially_refunded` | Commerce ledger: seller debited per allocation; tax liability reversed for refunded lines; commission refunded per seller agreement |
| `payment_intent.refund.succeeded` final | `returned` if all lines returned | `refunded` | — |
| `payment_intent.refund.failed` (`fallback_required`) | return `refund_status: action_required` | unchanged | Refund plan's fallback: store credit / alternate method; customer notified |

### 2.5 Dispute phase

| Intent / dispute event | Order `dispute_status` | Order `status` | Commerce ledger and marketplace |
| --- | --- | --- | --- |
| `dispute_alert.created` | `alerted` | unchanged | Dispute-prevention policy evaluated (may auto-refund → 2.4) |
| `dispute.inquiry_opened` | `inquiry` | unchanged | Evidence auto-assembled from order |
| `dispute.created` (`needs_response`) | `open` | if `closed`, reopens to `completed` (with `reopened_reason: dispute`) | Allocation rules decide the liable party; seller funds moved to *dispute hold* per rule |
| `dispute.evidence_submitted` | `open` | — | — |
| `dispute.won` | `won` | `completed` / `closed` restored | Hold released to seller balance |
| `dispute.lost` / `accepted` | `lost` or `partially_lost` | unchanged | Loss posted to the liable party; fee per fee rule; recovery waterfall if the seller balance is negative |
| `payment_intent.ach_return` (R10/R11 unauthorized) | `lost` | `on_hold` if goods not yet shipped | As lost; no representment on ACH |

### 2.6 NSF and managed retries

| Intent event | Order | Notes |
| --- | --- | --- |
| `payment_intent.retry_scheduled` (NSF, managed) | `payment_status: payment_exception` with `expected_resolution_at` | Subscriptions: next shipment held, service continues per merchant policy |
| `credential.funds_signal` → retry succeeded | back to `collected` | Exception cleared, timeline shows the signal that triggered it |
| Retry budget exhausted | `on_hold` → merchant dunning policy | Network and Nacha limits respected |

## 3. Multi-intent orders

When an order holds several intents (split tender, deposit + balance, re-collection), each intent is projected through its **allocations**:

- A refund of line `li_2` draws on the intent(s) whose allocations include `li_2`, in the order of the refund plan (default: reverse tender order — refund the card before the gift card, or the opposite if the merchant prefers to return stored value first).
- A dispute on one intent affects only the lines allocated to that intent.
- `payment_status` aggregates across intents; `payment_exception` is raised if **any** uncovered balance exists.

Example — retail split tender, $150 basket, gift card $50 + card $100 (card partially approved for $80, then cash $20):

| Tender | Intent | Status | Allocation |
| --- | --- | --- | --- |
| Gift card | `pi_gc` | `captured` $50 | lines pro rata 33.3% |
| Card | `pi_card` | `captured` $80 (partial approval accepted) | 53.3% |
| Cash | non-PSP tender on the order | recorded $20 | 13.3% |
| **Order** | — | `payment_status: collected` | Σ = $150 |

## 4. Why the order does not get its own payment retries

It is tempting to let the order "retry payment" by creating new intents. The platform keeps that to one case — **re-collection after an intent is canceled or failed beyond retry** — because everything else (soft declines, reauthorization, NSF retries, rerouting) belongs on the existing intent, where the network chain, the authentication and the evidence live. An order with five intents for one card purchase is the transaction-API pathology ST-003 exists to remove.

## 5. Order closure

An order closes when **all** of:

- every line is fulfilled, canceled or returned;
- every intent is terminal or `captured`/`partially_refunded`/`refunded` with funds settled;
- the merchant's return window has elapsed;
- every seller order has been paid out (marketplace);
- `dispute_window_closes_at` (max over captures) has passed with no open dispute — or the merchant chose `close_on_completion` and accepts that a late dispute reopens it.

Closing is reversible only by a dispute; everything else after closure is an exception case.

# 07 · Disputes and pre-disputes

> A dispute is the network (or BNPL provider, or ACH return) telling us the payer contests money that was captured. It is its own resource, linked to the exact capture it contests, the order lines that capture paid for and — in a marketplace — the seller who is liable. Pre-dispute alerts are separate resources, because most never become disputes.

The lifecycle mechanics (states, network flows, effect on the intent) are in [05 · Payment lifecycle](#05-payment-lifecycle) §8–9. This chapter specifies the resources, the automation and the evidence model.

## 1. Resources

### 1.1 Dispute (`dp_`)

```jsonc
{
  "id": "dp_1", "object": "dispute",
  "payment_intent": "pi_3Qx9...", "operation": "op_2",     // the capture being contested
  "order_id": "ord_8Kd2...",
  "network": "visa", "network_flow": "visa_collaboration",   // visa_allocation | visa_collaboration | mastercard | amex | discover |
                                                               // ach_unauthorized_return | bnpl_provider | instant_return_request
  "reason": { "network_code": "13.1", "category": "product_not_received",
              "canonical": "not_received" },                  // fraud | authorization | processing_error | not_received |
                                                               // not_as_described | credit_not_processed | canceled_recurring |
                                                               // duplicate | incorrect_amount | other
  "stage": "chargeback",                                      // inquiry | chargeback | pre_arbitration | arbitration
  "status": "needs_response",                                 // needs_response | under_review | won | lost | accepted | expired | withdrawn
  "amount": 7000, "currency": "USD",
  "disputed_lines": [ { "order_line_id": "li_1", "amount": 7000 } ],
  "funds": { "withdrawn": 7000, "fee": 1500, "reinstated": 0 },
  "evidence_due_by": "2026-12-17T23:59:59Z",
  "liability": { "authentication_liability_shift": false, "ce3_eligible": false,
                 "assessment": "merchant_liable_unless_delivery_proven" },
  "allocation": { "rule": "dar_not_received_seller_fulfilled", "liable_party": "seller",
                  "seller_id": "sel_A", "responder": "platform_with_seller_evidence",
                  "fee_bearer": "seller", "hold_applied": 7000 },
  "evidence": { "status": "draft", "auto_assembled": ["shipment_tracking", "proof_of_delivery", "order_receipt"],
                "requested_from_seller": { "requested_at": "...", "due_by": "..." } },
  "win_likelihood": { "estimate": 0.71, "interval": [0.62, 0.79], "model": "dispute_win_v4" },
  "history": [ { "stage": "chargeback", "status": "needs_response", "at": "..." } ],
  "related_alerts": ["dpa_1"],
  "created_at": "..."
}
```

### 1.2 Dispute alert (`dpa_`)

```jsonc
{
  "id": "dpa_1", "object": "dispute_alert",
  "source": "ethoca",                          // ethoca | verifi_cdrn | visa_rdr | visa_order_insight | mastercard_consumer_clarity | retrieval_request | amex_inquiry
  "type": "dispute_notification",              // fraud_confirmed | dispute_notification | data_request | auto_resolved
  "payment_intent": "pi_3Qx9...", "operation": "op_2",
  "match_confidence": "exact",                 // exact (ARN/NTI) | probable (amount, date, last4) | none
  "amount": 7000,
  "status": "action_required",                 // action_required | refunded | declined | resolved_by_rule | data_shared | expired
  "respond_by": "2026-11-23T12:00:00Z",
  "recommended_action": { "action": "decline_and_prepare_evidence", "reason": "delivered_with_signature",
                          "decision_ref": "dec_..." },
  "resolution": null
}
```

## 2. Automation: who does what by default

| Step | Default automation | Configurable in |
| --- | --- | --- |
| Match alert/dispute to intent and capture | ARN / network transaction id exact match; probable match by amount, date, last4, MID with a human queue for ambiguity | — |
| Decide on a pre-dispute alert | Rules: refund if amount ≤ threshold and reason ∈ {fraud_confirmed, not_received without tracking}; else decline and pre-assemble evidence | `dispute-policy.yaml → prevention` |
| Configure RDR | Issuer-side rules generated from the same policy, published to Visa RDR | `dispute-policy.yaml → rdr` |
| Respond to Order Insight / Consumer Clarity queries | Always share order details (lines, delivery, receipt, merchant contact) — data only, no refund | `dispute-policy.yaml → data_sharing` |
| Assemble evidence | From the order and intent: receipt, line items, AVS/CVV, 3DS result, device/IP, delivery tracking & POD, refund ARNs, terms accepted, prior undisputed transactions (CE 3.0), agent authority record | `dispute-policy.yaml → evidence` |
| Accept vs. represent | Accept when expected value of representment \< 0 (win likelihood × amount − effort cost − fee risk) or evidence missing | `dispute-policy.yaml → representment` |
| Submit before deadline | Auto-submit at `deadline − buffer` if evidence is complete; otherwise accept at deadline − buffer to avoid losing the right to choose | `dispute-policy.yaml` |
| Pre-arbitration | Re-evaluate with the issuer's new information; never auto-escalate to arbitration (fees) without a human or explicit rule | `dispute-policy.yaml → arbitration` |
| Marketplace allocation | Dispute allocation rules ([08](#08-marketplace-and-ledgers) §5) | `config/marketplace/dispute-allocation-rules.yaml` |

## 3. Evidence model

Evidence is assembled into typed items, each with provenance, so it can be reused across networks and audited:

| Evidence type | Source in this platform | Defends |
| --- | --- | --- |
| `receipt` | Order lines, totals, tax, merchant descriptor | All |
| `authentication` | Attempt: 3DS ECI, CAVV presence, liability shift, exemption | Fraud (Visa 10.4, MC 4837) |
| `ce3_prior_transactions` | Credential history: ≥2 undisputed captures 120–365 days old with matching IP/device + one of account/shipping address | Visa 10.4 |
| `avs_cvv` | Attempt results | Fraud |
| `device_and_ip` | Session | Fraud |
| `shipment_tracking`, `proof_of_delivery` | Fulfillment groups / shipments | Not received |
| `product_description`, `terms_accepted`, `return_policy` | Catalog snapshot on the line, checkout terms version | Not as described, cancellation |
| `refund_record` | Refund operations with ARN | Credit not processed, duplicate |
| `cancellation_record` | Subscription / mandate history | Canceled recurring |
| `customer_communication` | Merchant-supplied | All |
| `service_usage` | Merchant-supplied (logins, downloads, redemptions) | Digital goods |
| `agent_authority` | Purchase evidence record: agent id, mandate@version, instruction hash, step-up | Agentic purchases |
| `seller_statement` | Seller, through the seller portal / API | Marketplace |

## 4. Funds and ledger effects

| Event | Acquiring ledger | Commerce ledger (marketplace) |
| --- | --- | --- |
| Chargeback received | Dr merchant payable / Cr settlement cash (network debit); Dr merchant payable / Cr dispute fee revenue | Dr liable party (or `dispute_hold` if rule says hold first) / Cr PSP receivable |
| Won | Reverse both (fee per policy — some acquirers refund it on win) | Release hold back to the seller's balance |
| Lost | — (already withdrawn) | Final posting to liable party; fee to fee bearer; tax reversal per tax rule |
| Pre-arbitration lost / arbitration | Second debit and arbitration fee | As per the arbitration rule (often the platform, by default) |

## 5. Monitoring

Per merchant, sub-merchant and seller, daily:

- dispute count and ratio (disputes / settled transactions, by count and value);
- fraud-report ratio (TC40/SAFE) where available to us as acquirer;
- the VAMP-style combined ratio and the Mastercard ECM/EFM thresholds, as configured;
- prevention effectiveness: alerts → refunds, alerts → disputes avoided, RDR auto-resolutions;
- representment win rate by reason and by evidence type (feeds `win_likelihood`).

Breaching a warning threshold raises `merchant.dispute_ratio_warning` and, for marketplace sellers, may trigger a reserve increase or listing restrictions by rule.

# 08 · Marketplaces, two ledgers, tax liability and dispute allocation

> A marketplace needs two answers that a payments API alone cannot give: **where is the money** (the acquiring ledger) and **who owes what to whom** (the commerce ledger). The first is keyed by payments; the second by orders, line items and sellers. They reconcile to each other through one control account, every day, to the cent.

## 1. Parties and roles

| Role | Who | Examples of what it decides |
| --- | --- | --- |
| **PSP** (us) | Acquirer / payment facilitator of record; operates both ledgers | Pricing, reserves, network compliance, KYC/KYB |
| **Platform / marketplace** | Our client operating the marketplace or SaaS platform | Commission, fees, promotions, dispute policy, payout schedule |
| **Seller** (`sel_`) | A business selling through the platform | Its catalog, fulfillment, returns; responds to disputes when asked |
| **Merchant of record (MoR)** | The party legally selling to the buyer; on the statement descriptor; contracts with the cardholder | Determined by the fund-flow model |
| **Settlement merchant** | The party whose MID the transaction is processed under | Determines interchange profile, descriptor, network liability |
| **Liable party** | Who bears refunds, disputes and negative balances *in fact* | Configured per fund-flow model and rules |
| **Tax-liable party** | Who must collect and remit sales tax / VAT for a line | Determined per line and jurisdiction |

## 2. Fund-flow models

Every platform account picks one default model; it can be overridden per seller or per order. The names are ours; the right column maps them to what the market already knows.

| Model (`fund_flow`) | MoR | Settlement merchant | Disputes debited from | Refunds funded by | Negative balances | Equivalent elsewhere |
| --- | --- | --- | --- | --- | --- | --- |
| `platform_mor_separate_transfers` | Platform | Platform | Platform balance; recovered from seller by rule (transfer reversal) | Platform; recovered from seller by rule | Platform | Stripe Connect *separate charges and transfers* |
| `platform_mor_destination` | Platform | Platform | Platform; auto-reversal of the seller transfer by rule | Platform, reversal of transfer | Platform | Stripe Connect *destination charges* |
| `seller_mor_on_behalf_of` | Seller | Seller (descriptor, MCC, country) | Seller balance | Seller | Platform (contractually liable to PSP) | Stripe Connect *destination charges with on_behalf_of* |
| `seller_mor_direct` | Seller | Seller | Seller | Seller | Seller, then platform per agreement | Stripe Connect *direct charges* |
| `split_at_authorization` | Platform or seller (per `liable_account`) | Platform | Per `chargeback_logic` | Per split | Liable account | Adyen for Platforms *split instructions* with `platformChargebackLogic` |
| `payfac_submerchant` | Sub-merchant | Sub-merchant under the PayFac MID | Sub-merchant | Sub-merchant | PayFac (liable to the acquirer) | Classic PayFac / ISV |

Two consequences drive the rest of the design:

1. **The fund-flow model decides who is debited first; the rules decide who bears it last.** A platform-MoR marketplace is debited first for every chargeback (it is the merchant), and then recovers from the seller according to its allocation rules. A seller-MoR marketplace is the reverse.
2. **Payment allocations must exist at capture time.** Without knowing which lines (and therefore which sellers) a capture paid for, nothing downstream can be attributed. That is why `payment_intent.allocations[]` is populated from the order and why multi-capture carries line allocations.

## 3. The two ledgers

### 3.1 Acquiring ledger — "where is the money"

Owned by the PSP, per legal entity. Derived from the payment journal (never written directly). Keyed by **merchant account × currency × availability**. It is the PD-001 §12 ledger.

| Account | Normal balance | Moves on |
| --- | --- | --- |
| `scheme_receivable` | Dr | Capture (Dr), settlement (Cr), refund (Cr-side payable) |
| `settlement_cash:<bank>` | Dr | Network/acquirer settlement, payouts, chargeback debits |
| `merchant_payable:<acct>:pending/available/reserved` | Cr | Capture (Cr), fees (Dr), refunds (Dr), disputes (Dr), payouts (Dr) |
| `interchange_and_scheme_fees` | Dr | Clearing |
| `psp_fee_revenue` | Cr | Per pricing plan |
| `dispute_fee_revenue` | Cr | Chargeback fees |
| `merchant_reserve:<acct>` | Cr | Rolling / fixed reserves |
| `negative_balance_receivable:<acct>` | Dr | When a merchant payable goes below zero |

### 3.2 Commerce ledger — "who owes what to whom"

Owned by the PSP **on behalf of the platform**; one book per platform account. Derived from order, allocation and payment events. Keyed by **party × purpose × currency**. Its total equals the platform's `merchant_payable` in the acquiring ledger (the control account).

| Account | What it holds |
| --- | --- |
| `psp_receivable` | Mirror of the platform's merchant payable at the PSP (the control account) |
| `seller:<id>:pending` | Earned but not yet available to the seller (awaiting delivery, hold period, settlement) |
| `seller:<id>:available` | Payable to the seller on the next payout |
| `seller:<id>:reserve` | Held against future refunds/disputes (rolling or fixed) |
| `seller:<id>:dispute_hold` | Funds frozen for an open dispute allocated to the seller |
| `seller:<id>:receivable` | Negative balance owed by the seller to the platform |
| `platform:commission_revenue` | Commission and platform fees |
| `platform:processing_fee_expense` | PSP fees borne by the platform |
| `platform:promotion_expense` | Promotions funded by the platform |
| `platform:dispute_loss` | Disputes the platform absorbs |
| `tax:<jurisdiction>:payable:<liable_party>` | Tax collected, by who must remit it |
| `tips:payable:<recipient>` | Pass-through gratuities (QSR, delivery) |
| `buyer:store_credit`, `buyer:gift_card` | Stored-value liabilities |

### 3.3 The control invariant

```
acquiring.merchant_payable(platform)  ==  Σ commerce ledger balances (all accounts except psp_receivable)
                                      ==  commerce.psp_receivable
```

checked continuously and at every UTC day close. A break opens a reconciliation case; it is never "plugged".

## 4. Worked example — both ledgers, to the cent

**Setup.** Platform *MarketCo* is MoR (`platform_mor_separate_transfers`). The buyer ships to a US state with a marketplace-facilitator law, so MarketCo is tax-liable. Commission 15% of item price. Seller-charged shipping passes to the seller. PSP pricing 2.9% + $0.30 per capture, borne by MarketCo. Refund policy: commission refunded less a 20% admin fee (cap $5). Chargeback policy for seller-fulfilled "not received": seller liable, fee passed to seller, commission retained, tax reversed.

**Order** `ord_8Kd2` = $118.00

| Line | Seller | Item | Tax 10% | Shipping | Capture |
| --- | --- | --- | --- | --- | --- |
| li_1 Headphones | A | 60.00 | 6.00 | 4.00 | 70.00 (seq 1) |
| li_2 Case | B | 40.00 | 4.00 | 4.00 | 48.00 (seq 2, final) |

### Step 1 · Capture 1 ($70.00) and fee ($2.33)

| Ledger | Dr | Cr | Amount |
| --- | --- | --- | --- |
| Acquiring | scheme_receivable | merchant_payable:MarketCo | 70.00 |
| Acquiring | merchant_payable:MarketCo | psp_fee_revenue | 2.33 |
| Commerce | psp_receivable | seller:A:pending | 55.00 (60 + 4 − 9) |
| Commerce | psp_receivable | platform:commission_revenue | 9.00 |
| Commerce | psp_receivable | tax:US-XX:payable:marketplace | 6.00 |
| Commerce | platform:processing_fee_expense | psp_receivable | 2.33 |

### Step 2 · Capture 2 ($48.00) and fee ($1.69)

| Ledger | Dr | Cr | Amount |
| --- | --- | --- | --- |
| Acquiring | scheme_receivable | merchant_payable:MarketCo | 48.00 |
| Acquiring | merchant_payable:MarketCo | psp_fee_revenue | 1.69 |
| Commerce | psp_receivable | seller:B:pending | 38.00 (40 + 4 − 6) |
| Commerce | psp_receivable | platform:commission_revenue | 6.00 |
| Commerce | psp_receivable | tax:US-XX:payable:marketplace | 4.00 |
| Commerce | platform:processing_fee_expense | psp_receivable | 1.69 |

### Step 3 · Partial refund of li_2 ($44.00 = item 40 + tax 4; shipping not refunded)

Admin fee = min(20% × 6.00, 5.00) = 1.20, so commission refunded = 4.80.

| Ledger | Dr | Cr | Amount |
| --- | --- | --- | --- |
| Acquiring | merchant_payable:MarketCo | scheme_receivable (refund) | 44.00 |
| Commerce | seller:B:pending | psp_receivable | 35.20 (40 − 4.80) |
| Commerce | platform:commission_revenue | psp_receivable | 4.80 |
| Commerce | tax:US-XX:payable:marketplace | psp_receivable | 4.00 |

Seller B is left with 2.80 (= 4.00 shipping − 1.20 admin fee). MarketCo kept 1.20 of B's commission.

**Control check after step 3.** Acquiring: 70 − 2.33 + 48 − 1.69 − 44 = **69.98**. Commerce: A 55.00 + B 2.80 + commission 10.20 + tax 6.00 − fees 4.02 = **69.98** ✓

### Step 4 · Chargeback lost on capture 1 ($70.00 + $15.00 fee), seller A liable

| Ledger | Dr | Cr | Amount |
| --- | --- | --- | --- |
| Acquiring | merchant_payable:MarketCo | settlement_cash (network debit) | 70.00 |
| Acquiring | merchant_payable:MarketCo | dispute_fee_revenue | 15.00 |
| Commerce | seller:A:pending | psp_receivable | 64.00 (70 − tax 6; commission retained) |
| Commerce | tax:US-XX:payable:marketplace | psp_receivable | 6.00 (reversed where the jurisdiction permits) |
| Commerce | seller:A:pending | psp_receivable | 15.00 (fee passed through) |

Seller A: 55.00 − 79.00 = **−24.00** → the recovery waterfall (§5.4) moves it to `seller:A:receivable` and recovers it from A's reserve and future sales.

**Control check after step 4.** Acquiring: 69.98 − 85.00 = **−15.02**. Commerce: −24.00 + 2.80 + 10.20 + 0.00 − 4.02 = **−15.02** ✓ (MarketCo's negative balance at the PSP is covered by its other sales or its reserve.)

The same example is executed as a test in [`reference/marketplace-ledger.test.ts`](../../reference/marketplace-ledger.test.ts).

### Variant — commission refunded on chargeback

With `commission_on_chargeback: refund`, step 4 debits seller A 55.00 + 15.00 = 70.00, commission 9.00, tax 6.00. Seller A ends at −15.00; MarketCo's commission falls to 1.20. Platforms choose; the ledger does not care, but the choice must be in the seller agreement.

## 5. Dispute allocation — the rules engine

### 5.1 Strategies in the market, and how each is expressed here

| Strategy | Where it comes from | Rule expression |
| --- | --- | --- |
| **Platform absorbs** | Platforms that own risk decisions and the customer relationship (some delivery apps, platform-MoR marketplaces for fraud) | `liable: platform` |
| **Pass through to the seller of the disputed lines** | Most marketplaces for product disputes | `liable: seller_of_lines` |
| **Pro rata by split** | Adyen `deductAccordingToSplitRatio` | `liable: pro_rata_by_allocation` |
| **Designated liable account** | Adyen `deductFromLiableAccount`; Stripe direct charges | `liable: liable_account` |
| **Single account** | Adyen `deductFromOneBalanceAccount` | `liable: account, account: <id>` |
| **By reason code** | Fraud → whoever made the risk/authentication decision; not-received → whoever fulfilled; not-as-described → seller; credit-not-processed → whoever held the refund obligation; processing error → platform | `when: reason in […]` |
| **By fulfillment** | Marketplace-fulfilled (platform warehouse) → platform; seller-fulfilled → seller | `when: fulfillment.by = marketplace` |
| **Guarantee programmes** | A-to-z / money-back / purchase-protection style: the platform covers sellers who met conditions (tracking uploaded, shipped on time, signature over a threshold) | `when: seller.protection_eligible and evidence.has(tracking)` → `liable: platform` |
| **Threshold / tier** | Platform absorbs small disputes (cheaper than recovery) or for top-tier sellers | `when: amount <= 2500 or seller.tier = gold` |
| **Fee separate from amount** | Fee to platform, amount to seller (or the reverse) | `fee_bearer: platform \\| seller \\| liable` |
| **Who responds** | Platform responds with seller evidence on request; seller responds directly; collaborative with SLA and default | `responder: platform \\| seller \\| platform_with_seller_evidence` |

### 5.2 Rule format

Rules are an ordered list; the first match wins; a default rule is mandatory. They are versioned, signed and simulated before publication (`POST /v1/dispute_allocation_rules/simulate` replays the last 90 days of disputes and shows who would have borne what).

```yaml
# config/marketplace/dispute-allocation-rules.yaml (excerpt)
- id: dar_fraud_platform_decisioned
  when:
    reason.category: fraud
    payment.risk_decision_owner: platform        # the platform's risk/3DS policy approved it
  then: { liable: platform, responder: platform, fee_bearer: platform }

- id: dar_not_received_marketplace_fulfilled
  when: { reason.category: not_received, fulfillment.by: marketplace }
  then: { liable: platform, responder: platform, fee_bearer: platform }

- id: dar_not_received_seller_fulfilled
  when: { reason.category: not_received, fulfillment.by: seller }
  then:
    liable: seller_of_lines
    responder: platform_with_seller_evidence
    seller_evidence_sla: 5d
    on_seller_no_response: accept_and_charge_seller
    fee_bearer: seller
    hold: { when: dispute_opened, amount: disputed_amount }
```

### 5.3 What "seller of lines" means when a dispute spans sellers

A dispute names one capture; a capture may pay for lines of several sellers (single-capture orders). The allocation uses the capture's `line_allocations`:

1. If `disputed_lines` is known (from Order Insight data, or the merchant's matching), only those lines' sellers are liable.
2. Otherwise, pro rata by each seller's share of the capture.
3. Tax and shipping follow their line; platform fees follow the fee rule.

### 5.4 Recovery waterfall (negative seller balances)

When a liable seller's balance cannot cover a loss:

1. `seller:<id>:available`
2. `seller:<id>:pending` (future earnings already captured)
3. `seller:<id>:reserve`
4. Net against the next payouts (`seller:<id>:receivable`, recovered first from each future capture)
5. Debit the seller's bank account (only with a debit mandate on file)
6. Platform absorbs to `platform:dispute_loss`; collections case opened

The platform is always liable to the PSP for its own negative merchant payable — the waterfall governs only how the platform recovers from sellers.

## 6. Tax liability

### 6.1 The determination

For **each line and each jurisdiction**, the tax module (adapter over a tax engine such as Avalara, Vertex or an in-house engine) returns:

| Field | Values |
| --- | --- |
| `liable_party` | `seller`, `marketplace_facilitator`, `deemed_supplier` (platform), `buyer_reverse_charge`, `none` |
| `collected_by` | `platform`, `seller` |
| `remitted_by` | `platform`, `seller` |
| `invoice_issuer` | Who must issue the tax invoice |
| `rate`, `taxable_amount`, `tax_amount`, `inclusive` | From the engine |
| `rule_ref` | The jurisdiction rule that decided liability |

Inputs: ship-to, ship-from, seller establishment and registrations, platform registrations, product tax code, B2B (tax id) or B2C, consignment value (imports), who fulfils, and whether the platform "facilitates" the sale under that jurisdiction's definition.

### 6.2 Regimes the defaults cover (verify with tax counsel per jurisdiction)

| Regime | Platform is liable when | Notes |
| --- | --- | --- |
| US marketplace facilitator laws (every state with a sales tax, plus DC) | It facilitates the sale and crosses the state's threshold | Seller is relieved for those sales; platform collects, remits and reports |
| EU VAT e-commerce package (2021) | Imports ≤ €150 consignments to consumers; or EU supplies by non-EU-established sellers to consumers | Platform is the deemed supplier; IOSS for imports |
| UK | Goods in the UK sold by overseas sellers to consumers; imports ≤ £135 | Platform is deemed supplier |
| Australia | Low-value imported goods ≤ A$1,000 to consumers; some digital supplies | Platform liable for GST |
| India | E-commerce operators collect tax at source (TCS) under GST on seller supplies | Withholding, not full liability |
| Canada | Platform operators for certain GST/HST and provincial supplies by non-registered sellers | Federal and provincial rules differ |

Configured in [`config/marketplace/tax-responsibility.yaml`](../../config/marketplace/tax-responsibility.yaml). This package is a model, not tax advice.

### 6.3 Ledger consequences

- Tax collected is credited to `tax:<jurisdiction>:payable:<liable_party>`. If the seller is liable, it is paid out with the seller's funds (and reported); if the platform is liable, it is retained and remitted by the platform.
- **Refunds** reverse the tax on the refunded lines (credit note).
- **Lost chargebacks**: some jurisdictions permit a tax adjustment (bad debt / returned-sale relief) and some do not; the rule decides between `reverse_if_permitted` and `retain`.
- **Commission** is the platform's supply to the seller and may itself be subject to VAT/GST (often reverse-charged B2B across borders).
- **Information reporting**: US Form 1099-K (thresholds in config — they have changed repeatedly), EU DAC7 seller reporting, and equivalents — produced from the commerce ledger by seller and year.

## 7. Payouts, reserves and holds

- **Payout schedule** per seller: daily / weekly / on delivery confirmation; `delay_days` after capture or after delivery.
- **Reserves**: rolling (x% for n days), fixed (minimum balance), or event-based (dispute ratio breach, new seller, high-risk category). Reserves move `available → reserve` in the commerce ledger; the acquiring ledger is unchanged until the platform's own reserve moves.
- **Holds**: `dispute_hold` for open disputes (by rule), `fulfillment_hold` until delivery confirmation (common for new sellers), `compliance_hold` (KYC refresh).
- **Transfers** (`tr_`) move value between commerce-ledger parties (platform → seller); **payouts** (`po_`) move value out of the PSP to a bank account and touch both ledgers.

## 8. PayFacs and ISVs

A PayFac uses the same machinery with `fund_flow: payfac_submerchant`: each sub-merchant is a seller-like party with its own KYB, MCC, descriptor and liability; the commerce ledger is the PayFac's sub-merchant ledger; the PayFac is liable to us for every negative sub-merchant balance. The order resource is optional for them; the allocation is one sub-merchant per intent (`on_behalf_of`).

# 09 · Credential and Payments Intelligence

> Given a credential — a PAN on the PCI host, or a payment method, network token, fingerprint or BIN anywhere else — tell the merchant (or the platform's own decision points) what it is, what it will cost, how risky it is, how likely it is to be approved, and what to do to get the best outcome. Every answer carries its provenance, its freshness and an honest interval — or says it does not know.

This is EA-001 §12's "payment instrument intelligence", exposed as a product. It reuses the vault's credential model (`docs/vault/CREDENTIAL-PLATFORM.md` at the repository root) and the Decision Platform's records.

## 1. What it answers

| Section (`include[]`) | Question | Example fields |
| --- | --- | --- |
| `bin` | What is this card? | brand, network(s), funding (credit/debit/prepaid), product (classic, signature, world elite, commercial purchasing), issuer country & currency, regulated (Durbin) flag, commercial flag, reloadable, virtual, PAN length, co-badged debit networks |
| `issuer` | Who issued it and how do they behave? | issuer name/ID, country, supports partial auth, incremental auth, account updater participation, network token support, 3DS 2.x version & frictionless rate, typical response time, recent approval trend (anomaly flag from payment intelligence) |
| `tokens` | What credentials exist for it? | network token eligibility/status, PAR, wallet tokens seen, token lifecycle events |
| `lifecycle` | Is it still good? | expiry, account updater result (new PAN/expiry, closed, contact cardholder), last successful authorization age, last decline class |
| `cost` | What will it cost here? | predicted interchange + scheme fees per eligible rail and acquirer (credit vs. regulated debit vs. PIN-less debit), L2/L3 eligibility and saving, cross-border and FX fees, expected total cost with interval |
| `risk` | Is it dangerous? | early-warning signals (below), card-testing velocity, fraud-report history on our network, BIN-level fraud rate, risk band |
| `disputes` | How likely is a dispute, and can we win? | BIN/issuer/product dispute rate (by reason family), friendly-fraud propensity band, representment win rate for this issuer by reason |
| `approval` | Will it be approved? | predicted approval probability for the given context, per strategy option (PAN vs. network token, acquirer A vs. B, 3DS vs. exemption), with interval and `insufficient_evidence` when support is thin |
| `strategy` | What should we do? | recommended credential, authentication action, routing preference, message enrichment, retry policy, alternative methods to offer — each with expected uplift, interval, and a `decision_ref` |
| `funds` | Will it have money? | NSF likelihood band now, best next retry window, active funds signal (see [10](#10-nsf-signals-and-retries)) |

## 2. Inputs and context

```jsonc
POST /pci/v1/credential_insights            // PAN allowed only here (PCI host)
{
  "card": { "number": "4111111111111111", "exp_month": 12, "exp_year": 2029 },
  "context": {
    "amount": 11800, "currency": "USD",
    "merchant_account": "acct_...", "mcc": "5732",
    "channel": "ecommerce", "initiator": "customer",       // customer | merchant | agent
    "stored_credential": "first",                          // none | first | subsequent
    "recurring": false,
    "customer": { "id": "cus_...", "tenure_days": 410 },
    "device": { "ip_country": "US", "fingerprint": "dfp_..." },
    "shipping_country": "US",
    "candidate_acquirers": ["acq_A", "acq_B"]
  },
  "include": ["bin", "issuer", "cost", "risk", "disputes", "approval", "strategy", "funds"],
  "tokenize": true                                          // also return a pm_ so the PAN never travels again
}
```

Outside the PCI host, the same request takes one of `payment_method`, `network_token`, `credential_fingerprint` or `bin` (6–8 digits). With only a BIN, sections that need the credential (`lifecycle`, `funds`, credential-level `risk`) are returned as `unavailable` with a reason — never guessed.

## 3. Response shape

```jsonc
{
  "id": "ci_7Hq...", "object": "credential_insight",
  "credential": { "fingerprint": "cfp_9a...", "payment_method": "pm_...", "bin": "41111111", "last4": "1111" },
  "bin": { "brand": "visa", "funding": "credit", "product": "visa_signature", "commercial": false,
           "regulated_debit": false, "issuer_country": "US", "co_badged_networks": [],
           "source": "network_bin_table", "as_of": "2026-11-20" },
  "issuer": { "name": "Example Bank", "id": "iss_...", "supports": { "partial_authorization": true,
              "incremental_authorization": true, "account_updater": true, "network_tokens": true },
              "three_ds": { "version": "2.2", "frictionless_rate": 0.93 },
              "approval_trend": { "status": "normal", "detector": "approval_drop_v2" } },
  "cost": { "options": [
      { "rail": "visa", "acquirer": "acq_A", "credential": "network_token",
        "expected_cost": { "amount": 241, "interval": [228, 255] }, "components": { "interchange": 199, "scheme": 17, "psp": 25 } },
      { "rail": "visa", "acquirer": "acq_B", "credential": "pan",
        "expected_cost": { "amount": 252, "interval": [237, 268] } } ],
    "level3_saving": { "eligible": false } },
  "risk": { "band": "low", "score": 0.07,
            "early_warning": [
              { "signal": "network_fraud_report", "present": false, "window_days": 180, "source": "tc40_safe_on_our_volume" },
              { "signal": "card_testing_velocity", "present": false, "source": "consortium_on_our_network" },
              { "signal": "issuer_confirmed_fraud_alert", "present": false, "source": "ethoca_verifi" },
              { "signal": "account_compromise_flag", "status": "not_available", "reason": "not_received_by_acquirer" } ] },
  "disputes": { "bin_dispute_rate_bps": { "estimate": 41, "interval": [33, 50] },
                "friendly_fraud_band": "medium", "issuer_representment_win_rate": { "not_received": 0.64, "fraud": 0.38 } },
  "approval": { "probability": { "estimate": 0.946, "interval": [0.931, 0.958] },
                "by_option": [ { "option": "network_token@acq_A", "estimate": 0.957 },
                               { "option": "pan@acq_B", "estimate": 0.934 } ],
                "model": "approval_v7", "support": "adequate" },
  "strategy": {
    "decision_ref": "dec_ci_...", "propensity_logged": true,
    "recommendations": [
      { "decision_point": "credential", "action": "use_network_token", "expected_uplift_bps": 230, "interval_bps": [140, 320] },
      { "decision_point": "authentication", "action": "frictionless_3ds", "rationale": "liability shift at low friction for this issuer" },
      { "decision_point": "routing", "action": "prefer_acq_A" },
      { "decision_point": "message", "action": "send_stored_credential_first_indicator" } ] },
  "funds": { "nsf_likelihood_band": "low", "active_signal": null },
  "freshness": { "computed_at": "...", "valid_until": "..." },
  "disclosure_tier": "merchant_standard"
}
```

## 4. Early-warning signals — what exists and what does not

Honesty first: an acquirer/PSP does **not** see everything an issuer sees. Each signal declares its source and whether we actually receive it.

| Signal | Source | Available to a PSP? |
| --- | --- | --- |
| Fraud reports on transactions we processed | Visa TC40 / Mastercard SAFE (Fraud and Loss Database) | Yes, for our own volume, delayed (days to weeks) |
| Confirmed fraud / dispute-in-progress alerts | Ethoca, Verifi CDRN | Yes, for enrolled merchants' transactions |
| Card-testing and velocity patterns | Our own consortium across all merchants on the platform | Yes — the strongest real-time signal we own |
| Prior disputes on the same credential across our merchants | Our dispute data, keyed by credential fingerprint | Yes, **as a band**, governed by the usage policy and consent-holder rules (no raw cross-merchant history) |
| Account compromise lists (issuer-side, e.g. CAMS/ADC) | Network to issuers | Generally **no** — modelled as `not_available` until a programme agreement says otherwise |
| Account status (open/closed) | $0 account verification; account updater | Yes, at the cost of a verification |
| Issuer-side intelligence | Within a bank-owned PSP | Only within what the information barrier (D35) permits — default `not_available` |
| Bank-account risk (ACH) | Account validation, account-owner match, returned-entry history | Yes, through validation providers and our own return history |

## 5. How approval and strategy are computed

- **Approval probability** is a calibrated model over attempt outcomes on the platform's own volume, with features from BIN, issuer, credential type, MCC, amount band, channel, initiator, authentication, acquirer, time of day and recent issuer health. It reports an interval and the support behind it. When the context sits where the model has little data, it returns `support: insufficient` and **no point estimate** — PD-002 §12's "refuse before you answer".
- **Strategy** is the Decision Platform's answer at each decision point for this context, evaluated in *advisory* mode: same strategies, same policies, same record (with propensity, fallback and what was rejected), but nothing is dispatched. When the merchant later confirms a Payment Intent, the live decision may differ (newer data, different context) and the attempt's `decision_ref` says so.
- **Cost** comes from the versioned cost table (interchange programmes, scheme fees, PSP pricing) per eligible rail × acquirer × credential, including regulated-debit and PIN-less debit routing alternatives.
- **Disputes** combine BIN/issuer/product rates with the merchant's own history; representment win rates are by issuer and reason.

## 6. Governance

| Rule | Why |
| --- | --- |
| PAN accepted only on the PCI host; everywhere else references only | PCI scope |
| Cross-merchant facts are returned as bands, never as raw events | Consent-holder rules (CMP §6) and competition law |
| Every field carries `source`, `as_of` and, for estimates, an interval | Merchants and agents must know what is a fact and what is a model |
| Purpose-declared access (`purpose: authorization_strategy \| risk_review \| analytics`) | Usage policy (CMP §7): default deny, logged |
| Models that influence authorization or decline are under model-risk governance | ST-001 §09 |
| Insights requested per credential are metered and rate-limited | Prevents BIN-probing and card-testing via the insight API itself |
| `risk` and `disputes` sections require the `intelligence.risk` entitlement | Commercial packaging and abuse control |

## 7. Where it is used

- By the merchant before checkout: offer the right methods (e.g. show BNPL when approval probability for a card is low), pre-fill authentication preferences, choose to collect a deposit.
- By the merchant's ops: explain declines, prioritize dunning, set fraud review.
- By the platform itself: the same signals are features in the live decision points — the API is a view onto them, not a second system.
- By agents: the MCP tool `credential_insights_get` (tokens or BIN only, never PANs) lets an agent decide whether to ask the user for a different card before trying.

# 10 · NSF signals, credential registration and smart retries

> Insufficient funds is the most common recoverable decline in recurring and merchant-initiated payments. Retrying blindly burns network retry allowances, annoys issuers and costs fees; not retrying loses revenue. The platform registers credentials for funds and lifecycle notifications, learns when money is likely to be there, and tells merchants — or retries for them — at the right moment, inside every network and Nacha limit.

## 1. The loop

```mermaid
sequenceDiagram
  participant M as Merchant
  participant PI as Payment Intent
  participant CR as Credential registration
  participant SIG as Signal sources
  participant NET as Network / ACH
  M->>PI: confirm (MIT, subscription renewal)
  PI->>NET: authorize
  NET-->>PI: decline 51 (NSF) / MAC 25 / R01
  PI-->>M: payment_intent.retry_scheduled (managed) or payment_failed (retryable)
  M->>CR: POST /v1/credential_registrations {payment_method, purpose: nsf_recovery}
  CR->>SIG: enrol credential (network programme, open banking consent, internal models)
  SIG-->>CR: funds signal (e.g. payroll deposit observed / issuer advice window opened)
  CR-->>M: webhook credential.funds_signal {recommended_retry_at, confidence}
  alt managed retries
    CR->>PI: retry now (origin: scheduled_retry)
  else merchant-managed
    M->>PI: POST /confirm (re-confirm retryable failed intent)
  end
  PI->>NET: authorize (within retry limits)
  NET-->>PI: approved
  PI-->>M: payment_intent.captured
```

## 2. Credential registration (`crg_`)

A registration enrols one credential for one purpose with one or more **signal programmes**.

```jsonc
POST /v1/credential_registrations
{
  "payment_method": "pm_...",
  "purposes": ["nsf_recovery", "lifecycle_updates"],
  "programmes": ["network_funds_advice", "account_updater", "token_lifecycle", "open_banking_balance", "internal_model"],
  "consent": { "type": "stored_credential_agreement", "reference": "mdt_...@3" },
  "related_payment_intent": "pi_...",
  "expires_at": "2027-02-01T00:00:00Z"
}
```

| Programme | What it gives | Who operates it | Status in this design |
| --- | --- | --- | --- |
| `account_updater` | New PAN/expiry, closed account, contact cardholder | Visa Account Updater, Mastercard Automatic Billing Updater | Real programmes |
| `token_lifecycle` | Network token updates (reissue, suspend, delete) | Visa Token Service, Mastercard MDES | Real programmes |
| `network_funds_advice` | Issuer/network advice on when to retry | Mastercard Merchant Advice Codes on declines (e.g. 24–30 "retry after…"); any network or issuer real-time funds-availability notification service the PSP contracts for | MACs are real; a push "funds now available" service is **a programme agreement to negotiate with each network** — the API is designed for it, the source is pluggable |
| `open_banking_balance` | Balance / income events from the payer's bank, with consent | Open-banking aggregators (US: data-access under the payer's consent) | Real, consent-dependent, mostly for bank-account methods |
| `ach_account_signals` | Account status, returned-entry history | Account validation providers; our own return history | Real |
| `internal_model` | Predicted best retry time from our own history: issuer, BIN, payday cycles, time of day, prior recoveries | Us | Always available |

Registrations are listed, paused and canceled through the API; they expire with the consent that permits them.

## 3. Funds signals (`fsg_`)

```jsonc
{
  "id": "fsg_...", "object": "funds_signal",
  "registration": "crg_...", "payment_method": "pm_...",
  "source": "internal_model",                // network_funds_advice | open_banking_balance | ach_account_signals | internal_model | issuer_direct
  "type": "retry_window_opened",             // retry_window_opened | funds_likely_available | do_not_retry | credential_updated
  "recommended_retry_at": "2026-11-28T09:00:00-05:00",
  "window_ends_at": "2026-11-29T23:59:59-05:00",
  "confidence": { "estimate": 0.68, "interval": [0.59, 0.76] },
  "basis": ["issuer_payday_cycle", "prior_recovery_same_credential"],
  "network_constraints": { "retries_used": 3, "retries_allowed": 15, "window": "30d" },
  "related_payment_intents": ["pi_..."],
  "created_at": "..."
}
```

Webhooks: `credential.funds_signal`, `credential.updated` (account updater / token lifecycle), `payment_intent.retry_scheduled`, `payment_intent.retry_succeeded`, `payment_intent.retries_exhausted`.

## 4. Rules the retry engine never breaks

| Rule source | Constraint (defaults — verify before production) | How enforced |
| --- | --- | --- |
| Visa decline categories | Category 1 (issuer will never approve: e.g. 04, 07, 12, 14, 15, 41, 43, 46, 57, R0, R1, R3): **no** reattempt. Categories 2–4 (cannot approve now, data quality, generic — NSF `51` is category 2): up to **15 reattempts in 30 days** per credential/merchant, fees beyond | `retry-policy.yaml`; counter per (merchant, credential) |
| Mastercard Merchant Advice Codes | MAC 01 (updated info needed) → use account updater before retry; MAC 02 → retry later; **MAC 03 → never retry**; MAC 21 → recurring canceled, stop the series; MAC 24–30 → retry no earlier than 1h / 24h / 2d / 4d / 6d / 8d / 10d; excessive-attempt fees apply | `retry-policy.yaml` |
| Amex / Discover | Retry limits per their rules | `retry-policy.yaml` |
| Nacha | R01/R09 (insufficient/uncollected funds): **at most two re-presentments within 180 days** of the original settlement date; re-presented entries flagged `RETRY PYMT` | `retry-policy.yaml → ach` |
| Nacha | R02, R03, R04, R05, R07, R08, R10, R11, R16, R20, R29: no re-presentment | As above |
| Consent | Retries are MITs under the original stored-credential agreement or mandate; the schedule must not exceed what the customer agreed (e.g. one charge per billing period) | Mandate check before every attempt |
| Customer experience | Max holds per day on debit/prepaid; no retries in local night hours unless the signal is strong | Merchant preference |

## 5. Managed vs. merchant-managed

| Mode | Intent status after NSF | Who triggers the retry | Merchant sees |
| --- | --- | --- | --- |
| `managed_retries: true` | `processing` (`RETRY_SCHEDULED` internally) with `retry_schedule[]` | The platform, on a funds signal or model window | `payment_intent.retry_scheduled`, then `captured` or `retries_exhausted` → `failed` |
| `managed_retries: false` | `failed` with `retryability.retryable: true`, `retry_after`, `attempts_remaining_under_network_rules` | The merchant, by re-confirming the same intent | `payment_intent.payment_failed`, `credential.funds_signal` |

Managed mode is a decision point like any other: the schedule is chosen by a strategy, logged with propensity, and measured against a holdout (some NSF intents retried on the static schedule) so the recovery uplift is a measured number, not a claim.

## 6. Metrics

- Recovery rate within 7/14/30 days, vs. the holdout.
- Attempts per recovery (lower is better — fewer issuer hits).
- Network retry-limit breaches (target zero) and excessive-retry fees.
- Signal precision: share of signals followed by an approval within the window, by source.
- Customer complaints / disputes on recovered payments (a guardrail: recovery that produces "canceled recurring" disputes is not recovery).

# 11 · Industry playbooks — the same resources, five businesses

> One Order, one Payment Intent, one set of operations. What differs by industry is the **collection plan**, the **capture trigger**, the **authorization type** and a few profile defaults. Each playbook is a recipe of API calls with the states you will see. JSON request bodies for each are in [`examples/`](../../examples).

Profiles are set by `order.industry_profile` and expand to defaults in [`config/order-profiles.yaml`](../../config/order-profiles.yaml).

---

## 1. QSR — order-ahead, drive-thru, table service, delivery

| Default | Value |
| --- | --- |
| Collection plan | `pay_now` (counter, kiosk, app order-ahead), `authorize_then_capture_on_close` (table service, bar tabs) |
| Authorization type | `estimated` where tips are expected |
| Capture trigger | On order close (after tip) or immediately |
| Overcapture tolerance | Per network rules for MCC 5812/5813/5814 (commonly 20% for tips) |
| Offline | Store-and-forward allowed below a floor amount; deferred authorization risk tracked |

**Order-ahead in the app (pickup at 12:15)**

1. `POST /v1/orders` with lines and nested modifiers (`Burger → no onions; Combo → Drink → Large → Diet`), `fulfillment_groups: [{method: pickup_in_store, promised_at: 12:15, location_id}]`, `collection_plan: pay_now`.
2. `POST /v1/orders/{id}/place` → the order creates `pi_` and returns its `client_secret`; the app confirms with a wallet → intent `captured`, order `confirmed`, kitchen ticket fired at `promised_at − prep_time` (by station from `kitchen_station` attributes).
3. Item unavailable → `POST /v1/orders/{id}/amend` cancels the line → automatic partial refund (captured) → order `partially_refunded`.

**Table service with tip**

1. Open check: `POST /v1/orders` (`authorize_then_capture_on_close`), card dipped → `authorized` $64.20 (estimated).
2. Guests add dessert → `amend` adds lines; if over tolerance, `increment_authorization`.
3. Tip entered on the receipt → `POST /v1/orders/{id}/close {tip: 1200}` → capture $76.20 (within tolerance) → `captured`; tip credited to `tips:payable:staff` in the commerce ledger.

**Third-party delivery (aggregator)**: the aggregator is a **channel** (`channel.type: marketplace_partner`) — if the aggregator is MoR, the restaurant receives an order with `collection_plan: externally_collected` and the payment is a non-PSP tender recorded on the order. If the restaurant is MoR (white-label delivery), it is an ordinary intent with `fulfillment.method: delivery_third_party` and a delivery fee line payable to the courier.

**Split the bill by guest**: one order, several intents, each allocated to the guest's lines (or to equal shares), each captured independently.

---

## 2. E-retail — split shipments, backorders, pre-orders

| Default | Value |
| --- | --- |
| Collection plan | `authorize_then_capture_on_fulfillment` |
| Capture method | `multi` |
| Authorization type | `estimated` (if eligible) else `final` per network |
| Expiry policy | `reauthorize` (stored-credential consent collected at checkout) |
| Partial authorization | `reject` |

**Split shipment + backorder** — exactly the walkthrough in [05](#05-payment-lifecycle) §10: capture seq 1 on the first shipment, reauthorize the remainder before expiry, capture seq 2 final on the last shipment.

**Pre-order (ships in 6 weeks)**: `verify_now_charge_later` → `$0` verification on confirm (stored credential `first`), order `confirmed`, `payment_status: unpaid`; at release, the collection plan creates an MIT intent with `automatic` capture. The order gets `payment_exception` if it declines, and NSF retry rules apply.

**Return by mail**: `POST /v1/orders/{id}/returns` (lines, reason) → label → on receipt `POST /v1/returns/{id}/receive {condition}` → refund plan executes partial refund(s) against the capture(s) that paid for the lines.

**BOPIS**: fulfillment `pickup_in_store`; capture on handover (`POST /v1/orders/{id}/fulfillments/{fg}/complete`); unclaimed after N days → cancel lines → reversal.

---

## 3. Retail — card present, multi-tender, layaway, exchanges

| Default | Value |
| --- | --- |
| Collection plan | `pay_now` with `split_tender` |
| Partial authorization | `accept_and_collect_remainder` |
| Capture | `automatic` (sale) |
| Offline | Store-and-forward per terminal profile |

**Multi-tender**: order total $150 → gift card intent captures $50 → card intent is partially approved for $80 → POS prompts → cash $20 recorded as a tender → order `collected` (see [06](#06-order-payment-reflection) §3).

**Return without receipt**: lookup by card fingerprint (the credential intelligence fingerprint — never the PAN) finds the original order → refund to the original method; if none is found, merchant policy issues store credit (stored-value liability in the commerce ledger).

**Uneven exchange**: return line + new line on the same order → net difference collected (new intent) or refunded (refund operation).

**Layaway**: `deposit_then_balance` → deposit intent `captured` now, balance intent created at pickup (or by schedule under a mandate); cancellation refunds the deposit less a policy fee.

---

## 4. Marketplace

| Default | Value |
| --- | --- |
| Fund flow | `platform_mor_separate_transfers` (or per seller) |
| Collection plan | `authorize_then_capture_on_fulfillment` per seller order |
| Capture | `multi`, one capture per seller shipment |
| Disputes | Allocation rules ([08](#08-marketplace-and-ledgers) §5) |
| Tax | Facilitator determination per line |

Calls: create sellers (`POST /v1/sellers`, KYB via onboarding link) → create the order with `seller_id` on each line → the platform derives `seller_orders[]` with commission and tax responsibility → sellers fulfil their own groups (captures per group) → seller balances pending → available after delivery + delay → payouts. Refunds and disputes follow lines to sellers. See the worked ledger example in [08](#08-marketplace-and-ledgers) §4.

---

## 5. PayFac / ISV platform

`fund_flow: payfac_submerchant`; each sub-merchant is onboarded (`POST /v1/sellers` with `role: submerchant`), has its own MID/descriptor; intents carry `on_behalf_of: sel_…`; platform fees via `application_fee` allocations; the PayFac is liable for sub-merchant negative balances; orders optional.

---

## 6. Enterprise omnichannel (with its own OMS)

Integrate at the Payment Intent level with `order_reference`; optionally mirror the OMS order into the Order resource (lines and fulfillment events only) to gain line-level refunds, dispute evidence and allocation, without moving the OMS. The same customer pays in-store (terminal session → intent), online (web session → intent) and via an agent (agent session → intent); one customer and one credential across channels, because the vault keys credentials to the consent holder, not the channel.

---

## 7. Agentic checkout

An agent creates the order through the MCP server or the API under a delegated mandate; `order.buyer_agent = {agent_id, mandate: mdt_…@v}`; constraint binding checks the mandate's scope and headroom before any attempt; step-up above the mandate's threshold sends the intent to `requires_action` with `action.type: consumer_confirmation`; the purchase evidence record holds the authority record for any later dispute.

# 12 · Developer experience — the Payments Developer Portal (PDP)

> ST-003 §33: a domain model does not by itself produce a Stripe-class developer experience. This chapter is the portal's information architecture, the API conventions every resource follows, the event catalog, the sandbox, and how time-dependent lifecycles (expiry, disputes, NSF) are made testable in minutes.

## 1. Portal information architecture

```
Payments Developer Portal
├── Get started
│   ├── Quickstart: accept a payment in 10 minutes (Payment Intent + hosted session)
│   ├── Quickstart: create and pay an order (Order → Payment Intent)
│   ├── Quickstart: marketplace in an afternoon (sellers, allocations, payouts)
│   └── Keys, modes, API versions
├── Concepts
│   ├── The resource model (01)               ├── Payment lifecycle (05)
│   ├── Orders (02)                           ├── How payments move orders (06)
│   ├── Payment Intents (03)                  ├── Disputes (07)
│   ├── Operations & attempts (04)            ├── Marketplaces & ledgers (08)
│   └── Four state models                     └── Credential intelligence (09), NSF (10)
├── Guides by industry (11): QSR · e-retail · retail · marketplace · PayFac · enterprise · agentic
├── API reference (generated from openapi/*.yaml — never hand-written)
│   Orders · Catalog · Payment Intents · Operations · Attempts · Disputes · Dispute alerts ·
│   Sellers · Allocations · Ledgers · Transfers · Payouts · Credential insights · Registrations · Funds signals ·
│   Capabilities ("can I?") · Events & webhooks · Test helpers
├── Events & webhooks: catalog, payloads, signing, replay
├── Errors: canonical result codes, retryability, error types
├── Testing: test cards, test bank accounts, scenario cards, test clocks, simulators
├── SDKs & tools: Node, Python, Java, Go, .NET, iOS, Android, CLI, Postman, MCP server, agent skills
├── Changelog & versioning
└── Status & support
```

The portal is generated: API reference from the OpenAPI files; event payloads from the same schemas; error tables from the canonical-result registry; test scenarios from the sandbox's scenario registry. A field that is not in the spec does not exist.

## 2. Conventions every endpoint follows

| Convention | Rule |
| --- | --- |
| Base URLs | `https://api.<psp>.com/v1` · PCI host `https://pci.<psp>.com/pci/v1` (the only place a PAN is accepted) · sandbox `https://sandbox.api.<psp>.com/v1` |
| Auth | `Authorization: Bearer sk_live_…` / `sk_test_…`; restricted keys with per-resource scopes; OAuth for platforms acting for connected accounts (`On-Behalf-Of: acct_…`) |
| Versioning | Date versions (`Psp-Version: 2026-11-15`), pinned per account at first call; additive changes are not versioned; breaking changes ship behind a new date with a migration guide and a compatibility window |
| Idempotency | `Idempotency-Key` **required** on every POST; 24h replay of the original response; same key + different body → `409 idempotency_conflict` |
| Concurrency | Orders are versioned; `If-Match: <version>` on updates; `409 version_conflict` on mismatch |
| IDs | Prefixed, opaque, ≤ 64 chars (`ord_`, `pi_`, `op_`, `att_`, `dp_` …) |
| Money | Integer minor units + ISO-4217 currency; decimal quantities as strings |
| Time | RFC 3339 UTC; local times include offset where business-meaningful (pickup windows) |
| Expansion | `expand[]=operations.attempts`, `expand[]=payments` up to 3 levels |
| Pagination | Cursor (`starting_after`, `ending_before`, `limit ≤ 100`), `has_more` |
| Filtering | `created[gte]`, `status`, `order_id`, `seller_id` … documented per list |
| Errors | `{ error: { type, code, message, param, request_id, result?, doc_url } }`; `type ∈ invalid_request, authentication, permission, idempotency, conflict, rate_limit, api` and payment results carried as a canonical `result` |
| Metadata | 50 keys × 500 chars on every resource; never used by the platform for decisions |
| Rate limits | Per key and per resource family; `429` with `Retry-After` |
| Request IDs | `Request-Id` on every response; quoted in logs and support |

## 3. The canonical result (errors that mean the same thing everywhere)

```json
{
  "outcome": "declined",
  "decided_by": "issuer",
  "reason": "insufficient_funds",
  "class": "soft",
  "retryability": { "retryable": true, "retry_after": "2026-11-28T09:00:00Z", "attempts_remaining_under_network_rules": 14 },
  "customer_message_key": "card_declined_try_again_later",
  "network_advice": { "source": "mastercard_mac", "code": "25" }
}
```

One `reason` enumeration covers every method (`insufficient_funds` is the same for a card `51`, an ACH `R01` and a BNPL "limit exceeded"). Processor codes are never exposed; `network_advice` is summarized because merchants must obey it.

## 4. Webhooks

- At-least-once, signed (`Psp-Signature: t=…, v1=HMAC-SHA256`), monotonic `sequence` per resource, idempotent `event.id`.
- Retries with exponential backoff for 3 days; dead-letter; **replay** from the portal or `POST /v1/events/{id}/redeliver`.
- Thin events with `data.object` snapshot and `data.previous_attributes`; `cause` links an order event to the payment event that produced it.

## 5. Event catalog

| Family | Events |
| --- | --- |
| Order | `order.created`, `order.placed`, `order.confirmed`, `order.on_hold`, `order.updated`, `order.payment_status_changed`, `order.payment_attention_required`, `order.payment_exception`, `order.fulfillment_updated`, `order.completed`, `order.canceled`, `order.expired`, `order.return_created`, `order.return_received`, `order.refunded`, `order.dispute_updated`, `order.closed` |
| Payment Intent | `payment_intent.created`, `.requires_action`, `.processing`, `.authorized`, `.partially_authorized`, `.amount_increased`, `.authorization_expiring`, `.reauthorized`, `.reauthorization_failed`, `.authorization_expired`, `.authorization_released`, `.partially_captured`, `.captured`, `.capture_failed`, `.payment_failed`, `.retry_scheduled`, `.retry_succeeded`, `.retries_exhausted`, `.canceled`, `.refund.created`, `.refund.succeeded`, `.refund.failed`, `.partially_refunded`, `.refunded`, `.disputed`, `.dispute.closed`, `.finality_changed`, `.funds.available`, `.ach_return` |
| Dispute | `dispute_alert.created`, `dispute_alert.resolved`, `dispute.inquiry_opened`, `dispute.created`, `dispute.updated`, `dispute.evidence_requested_from_seller`, `dispute.evidence_submitted`, `dispute.won`, `dispute.lost`, `dispute.pre_arbitration`, `dispute.closed` |
| Marketplace | `seller.created`, `seller.updated`, `seller.requirements_due`, `allocation.created`, `balance.available`, `transfer.created`, `transfer.reversed`, `payout.paid`, `payout.failed`, `seller.negative_balance`, `reserve.updated` |
| Intelligence | `credential.updated`, `credential.funds_signal`, `credential_registration.expired`, `issuer.approval_anomaly` |
| Advanced | `operation.created`, `operation.succeeded`, `operation.failed`, `attempt.completed` (opt-in) |

## 6. Sandbox — making time-dependent lifecycles testable

Payments lifecycles take days to months. The sandbox makes them take seconds.

| Tool | Endpoint | Use |
| --- | --- | --- |
| **Test clocks** | `POST /v1/test_helpers/test_clocks`, `…/{id}/advance` | Attach orders/intents to a clock; advance 9 days to trigger `authorization_expiring` and reauthorization; advance 45 days for dispute windows |
| **Scenario cards** | Test PANs (see repository README) + scenario tokens like `pm_card_reauth_declines`, `pm_card_nsf_then_funds_day_3`, `pm_card_partial_auth_80pct`, `pm_card_dispute_not_received` | Deterministic outcomes for every branch in chapter 05 |
| **Dispute simulator** | `POST /v1/test_helpers/payment_intents/{id}/dispute {reason, network, stage}` | Create alerts, chargebacks, pre-arbitration |
| **Alert simulator** | `POST /v1/test_helpers/dispute_alerts {source: ethoca\|cdrn\|rdr}` | Test prevention rules |
| **ACH returns** | `POST /v1/test_helpers/payment_intents/{id}/ach_return {code: R01}` | NSF and unauthorized returns |
| **Funds signals** | `POST /v1/test_helpers/credential_registrations/{id}/signal` | Exercise managed retries |
| **Settlement & payouts** | `POST /v1/test_helpers/settlements/run` | Move funds to available, run payouts, see both ledgers |
| **Unknown outcomes** | Scenario card `timeout_then_approved` | See recovery own a timeout |

Every sandbox scenario is also a **contract test**: the SDKs' test suites run them nightly against the sandbox.

## 7. SDKs, CLI and tooling

- Generated SDKs (Node, Python, Java, Go, .NET, Ruby, PHP) from the OpenAPI files, hand-finished for idempotency helpers, webhook verification, pagination iterators, and typed events.
- Mobile SDKs (iOS, Android) and web elements for sessions (card, wallet, bank, BNPL), 3DS and redirects.
- Terminal SDK for card-present (sessions with `channel: terminal`).
- CLI: `psp listen` (forward webhooks to localhost), `psp trigger payment_intent.authorization_expiring`, `psp clocks advance`, `psp logs tail`.
- Postman collection and OpenAPI files downloadable from the portal.
- **MCP server and agent skills** — [13](#13-mcp-and-skills).

## 8. How DX is measured

Time to first successful payment (sandbox), time to first live payment, time to production for each playbook, webhook delivery success, support tickets per 1,000 integrations, and SDK error rates by `code` (a code that many integrators trip on is a design bug, not a documentation bug).

# 13 · MCP server and agent skills

> Agents read the API as their user interface (ST-003 §05). The MCP server exposes the same resources — not a second "agent API" — with tool annotations that tell an agent what is read-only, what moves money, and what needs a human. Skills teach an agent (or a developer's coding assistant) the procedures: how to integrate, how to operate the lifecycle, how to answer a dispute, how to configure a marketplace.

## 1. The MCP server

- Location: [`mcp/`](../../mcp) — a dependency-free TypeScript server (`server.ts`, Node 22.18+) speaking MCP over stdio (JSON-RPC 2.0: `initialize`, `tools/list`, `tools/call`, `resources/list`, `resources/read`, `prompts/list`, `prompts/get`).
- Tools are declared in [`mcp/tools.json`](../../mcp/tools.json); each maps to one REST call. The server is a thin, policy-enforcing proxy: it never holds business logic.
- Configuration via environment: `PSP_API_BASE` (default sandbox), `PSP_API_KEY` (restricted key recommended), `PSP_ALLOW_LIVE` (must be `true` to use a live key), `PSP_ALLOW_MONEY_MOVEMENT` (default `false` — money-moving tools refuse unless enabled), `PSP_ON_BEHALF_OF` (platform acting for a seller).

### 1.1 Tool families

| Family | Tools (excerpt) | Annotations |
| --- | --- | --- |
| Orders | `orders_create`, `orders_get`, `orders_list`, `orders_amend`, `orders_place`, `orders_cancel`, `orders_fulfill_group`, `orders_create_return`, `orders_timeline` | create/amend: not destructive; cancel: destructive |
| Catalog | `catalog_search`, `catalog_get_product`, `catalog_price_quote` | read-only |
| Payment Intents | `payment_intents_create`, `payment_intents_get`, `payment_intents_list`, `payment_intents_confirm`, `payment_intents_capture`, `payment_intents_increment_authorization`, `payment_intents_reauthorize`, `payment_intents_cancel`, `payment_intents_refund`, `payment_intents_get_lineage`, `payment_intents_explain_decisions` | capture/refund/cancel/reauthorize: money movement — require `confirm: true` and an idempotency key |
| Disputes | `disputes_list`, `disputes_get`, `disputes_draft_evidence`, `disputes_submit_evidence`, `disputes_accept`, `dispute_alerts_list`, `dispute_alerts_resolve` | submit/accept: destructive, human confirmation recommended |
| Marketplace | `sellers_list`, `sellers_get`, `allocations_preview`, `ledger_balances`, `ledger_entries_list`, `dispute_rules_simulate`, `payouts_list` | read-only except none |
| Intelligence | `credential_insights_get` (**payment method, token, fingerprint or BIN only — never a PAN**), `credential_registrations_create`, `funds_signals_list` | — |
| Platform | `capabilities_can_i` (the "can I?" check), `events_list` | read-only |
| Sandbox | `test_clocks_advance`, `test_simulate_dispute`, `test_simulate_ach_return`, `test_simulate_funds_signal` | sandbox keys only |

### 1.2 Safety rules enforced by the server

1. **No PAN ever.** Any argument matching a Luhn-valid 13–19 digit sequence is rejected before it leaves the process (`pan_not_allowed_in_mcp`).
2. **Money movement is opt-in twice**: the server must be started with `PSP_ALLOW_MONEY_MOVEMENT=true`, and each call must carry `confirm: true`. Without both, the tool returns a dry-run description of what it would do.
3. **Idempotency by default**: if the agent omits `idempotency_key`, the server derives one from the tool name + canonical arguments, so an agent retrying a timed-out call cannot double-capture.
4. **Live mode is explicit**: a `sk_live_` key is refused unless `PSP_ALLOW_LIVE=true`.
5. **Mandates bound agents**: when acting for a consumer, the agent passes `mandate`; the API (not the MCP server) enforces scope and headroom, and the purchase evidence record captures the agent identity.
6. **Outputs are summarized for agents**: lineage and decision explanations return compact trees, not raw attempt dumps; PII is masked per the key's disclosure tier.

### 1.3 Resources and prompts

- Resources: `psp://docs/{chapter}` (these docs), `psp://openapi/{domain}` (the specs), `psp://config/{file}` (the configuration reference).
- Prompts: `explain_payment` (lineage + why), `reconcile_order` (order vs. intents vs. ledger), `prepare_dispute_response`, `diagnose_declines`.

### 1.4 Using it

```bash
cd commerce-platform/mcp
PSP_API_BASE=http://localhost:4242/v1 PSP_API_KEY=sk_test_... node server.ts      # stdio
```

Claude Code / Claude Desktop configuration:

```json
{ "mcpServers": { "psp-commerce": {
    "command": "node", "args": ["commerce-platform/mcp/server.ts"],
    "env": { "PSP_API_BASE": "https://sandbox.api.example-psp.com/v1", "PSP_API_KEY": "sk_test_..." } } } }
```

## 2. Agent skills

Skills live in [`skills/`](../../skills), one folder each with a `SKILL.md` (YAML front matter: `name`, `description`) — the format Claude Code and the Agent SDK load. They are procedures, not reference: each says when to use it, the steps, the checks, and the mistakes to avoid, and points at the MCP tools.

| Skill | Use it when | What it does |
| --- | --- | --- |
| `psp-order-checkout-integration` | Building a checkout, POS or app on the Order + Payment Intent resources | Chooses the collection plan for the industry, generates the order payload, wires webhooks, sets up the sandbox scenarios to test |
| `psp-payment-lifecycle-operations` | Operating payments: captures, reauthorizations, refunds, expiring authorizations | Reads lineage, decides the safe operation, respects the rules in chapter 05 §12 |
| `psp-dispute-management` | Responding to alerts and disputes | Assembles evidence, estimates win likelihood, decides accept/represent, respects deadlines; marketplace allocation awareness |
| `psp-marketplace-ledger-setup` | Configuring a marketplace or PayFac | Picks a fund-flow model, writes dispute allocation and tax rules, simulates them, explains both ledgers |
| `psp-credential-intelligence-and-retries` | Improving approval and recovery | Uses insights to pick strategies; sets up registrations and NSF retries inside network limits |

## 3. Why there is no separate "agent API"

ST-003 A11: agents are a channel, not a product. The MCP tools call exactly the endpoints a developer calls, the agent's purchase is an ordinary Order and Payment Intent with `channel: agent` and a mandate, and every capability shipped to the API is available to agents on the day it ships.

# 14 · The application data model and its configuration

> One database model for the whole application — tenancy, catalog, commerce, payments, disputes, both ledgers, marketplace, tax, intelligence, configuration and the platform plumbing — validated by loading it into PostgreSQL 16 and posting the worked marketplace example into it.

Files: [`data-model/schema.sql`](../../data-model/schema.sql) (DDL), [`data-model/ERD.md`](../../data-model/ERD.md) (relationships), [`data-model/DATA-DICTIONARY.md`](../../data-model/DATA-DICTIONARY.md) (every column, generated), [`data-model/seed-worked-example.sql`](../../data-model/seed-worked-example.sql) (both ledgers, reconciled).

## 1. Schemas

| Schema | Holds | System of record for | Owner (ST-001 group) |
| --- | --- | --- | --- |
| `tenancy` | Legal entities, accounts (platform → merchant → seller), MIDs, locations, terminals, keys, access grants | Who is who, under which PSP entity | Client platform |
| `catalog` | Products, variants, modifier groups, price books | What can be sold | Commerce platform |
| `customer` | Customers, payment methods (vault references), versioned mandates | Consent and credentials *references* (the vault holds secrets) | Credential platform |
| `commerce` | Orders, versions, lines, modifiers, bundles, discounts, fees, tips, tax lines, fulfillment, shipments, tenders, returns, seller orders, timeline | The commercial transaction | Commerce platform |
| `payments` | Payment intents, intent versions, allocations, operations, line allocations, attempts, external references, decision records, recovery cases, retry schedules | The obligation to collect and every try at it | Processing platform |
| `disputes` | Disputes, lines, stage history, evidence, alerts | Contested money | Payment resolution |
| `ledger` | Accounts, journal entries, postings (both ledgers), balances view, reconciliation runs | Financial truth | Money movement |
| `marketplace` | Commission plans, seller agreements, allocations, transfers, payouts, reserves, dispute rule sets, negative-balance cases | Who owes whom | Money movement + Commerce platform |
| `tax` | Registrations, determinations, remittance periods | Who must remit what | Commerce platform (with tax partner) |
| `intelligence` | Issuers, BIN ranges, insights, credential signals, registrations, programmes, funds signals, retry counters | What we know about credentials | Payment intelligence |
| `config` | Versioned signed configuration documents, entitlements | What exists, is bought, permitted and chosen | Governance and data |
| `platform` | Events, outbox, webhook endpoints and deliveries, idempotency keys, audit log, test clocks | The external contract's plumbing | Developer platform |

82 tables and views. Every tenant-scoped table carries `account_id`; row-level security policies filter by the accounts the caller may act for.

## 2. Invariants enforced by the database

| Invariant | How |
| --- | --- |
| Every journal entry balances | Deferred constraint trigger `ledger.assert_balanced` |
| Ledger is append-only | `BEFORE UPDATE OR DELETE` triggers raise |
| Ledger derivation is idempotent | `UNIQUE (ledger, source_event_id, event_type)` |
| One operation per idempotency key per intent | `UNIQUE (payment_intent_id, idempotency_key)` |
| Capture sequences are unique per intent | Partial unique index on `capture_sequence` |
| Refunds + chargebacks never exceed captures | `CHECK` on `payment_intent` |
| Fulfilled + canceled ≤ ordered; refunded ≤ ordered | `CHECK` on `line_item` |
| Attempt sequences are unique per operation | `UNIQUE (operation_id, sequence)` |
| One published configuration per document and scope | Partial unique index |
| No PAN anywhere | No column can hold one; BIN-8 is the longest card prefix outside the vault |

Invariants that span services (the control-account reconciliation between the two ledgers, the order projection, network retry limits) are enforced by the application and checked by `ledger.reconciliation_run` and `intelligence.retry_counter`.

## 3. Read and write paths

- **Writes** go through the API → domain service → transactional outbox (`platform.outbox`) → journal. The ledgers are **derived** from the journal by idempotent consumers; nothing writes to `ledger.*` from a request handler.
- **The order projection** (`commerce.order.payment_status`, totals) is recomputed from intents on every payment event; the reference algorithm is `reference/order-projection.ts`.
- **Hot-path reads** (authorization) never touch this database for configuration — they read signed snapshots compiled from `config.document`.
- **Partitioning** (production): `payments.attempt`, `payments.operation`, `ledger.posting`, `platform.event` and `platform.webhook_delivery` by month; `commerce."order"` by account hash for the largest tenants.

## 4. Configuration

All configuration lives in [`config/`](../../config) as YAML sources of signed documents. The guide is [`config/README.md`](../../config/README.md); the essentials:

- **Authority levels** (regulator → network → PSP → platform → PayFac → merchant → seller → learned strategy). Lower levels narrow; they never widen.
- **What each file controls**: authorization validity; lifecycle policy (reauthorization, partial authorization, capture tolerance, refunds, unknown outcomes, ACH finality); retry limits; dispute policy; rail declarations; industry profiles; credential intelligence; marketplace fund flows, commission, payouts, reserves; dispute allocation rules; tax responsibility; entitlements and packages; platform conventions and retention.
- **Change lifecycle**: draft → validate (including cross-level conflicts) → simulate (for money-affecting rule sets) → approve by change tier → publish signed → expose by predicate → measure against the holdout.
- **Per-request overrides** live on the resource (`payment_intent.policies`, `order.collection_plan`) and are bounded by the same rules.

## 5. Running it locally

```bash
# 1. Database (PostgreSQL 16)
createdb psp && psql -d psp -f commerce-platform/data-model/schema.sql
psql -d psp -f commerce-platform/data-model/seed-worked-example.sql      # prints the reconciled balances

# 2. Regenerate the data dictionary after schema changes
python3 commerce-platform/scripts/gen_data_dictionary.py "dbname=psp"

# 3. Reference model and MCP server tests
npm run commerce:test
```