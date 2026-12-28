# Finance lifecycle

**Last verified:** 2026-09-03 · **Owner:** shouq
**Corrected 2026-12-28 (module 7, owner decision 225):** the sections on the
invoice, the receipt, the remittance and the insurer statement.

> 🔴 **GROSS, NEVER NET (decision 225).** The commission is not subtracted from
> an invoice, a remittance, an insurer's account or a bank match. Premium 1,000
> and commission 120 are **two movements**; no column, screen or total holds 880.
> Until module 7 this file taught `premiumAmount − commissionDeducted` in four
> places, and the code did it. The database now refuses a net total
> (`Invoice_total_is_gross`).
>
> **And the line is the INSTALMENT, not the invoice.** Every receipt, remittance
> and statement line hangs on an `InvoiceInstalment`; an invoice paid at once has
> one. Where a paragraph below says "one receipt per invoice", read "per
> instalment, and part payments are allowed". Nothing is sent to the insurer
> until an instalment is collected **in full**.

## What this is

The path premium money takes once a policy is bound: billing the client
(Invoice), collecting it (Receipt), reconciling and remitting to the insurer
(Remittance), the commission ledger, and the accounting/ageing reads. Domain D,
Processes 31–40. Source: `IBMS_Full_Scope_Context_Document.docx` Part 3.6.
Policy placement/issuance/endorsement is `meta/context/policy-lifecycle.md`;
claims payouts are `meta/context/claims-lifecycle.md`.

**Domain D is complete.** Processes 31 (Premium Billing), 32 (Collection),
33 (Client Accounting), 34 (Insurer Accounting), 35 (Commission Calculation),
36 (Commission Reconciliation), 38 (Payment Processing), 39 (Bank
Reconciliation) and 40 (Financial Reporting) are built in `ibms-app`; #37
Refund Management is covered under `policy-lifecycle.md`'s endorsement section
(the endorsement-driven `Refund` + maker/checker).

## The shapes

```
Invoice
  policyId: string?                      # required by #31's DTO; nullable in schema for later non-policy invoices
  customerId: string                     # DERIVED from the policy — never a client input
  invoiceType: string                    # 'new_business_premium' (#31) | 'endorsement_adjustment' | 'renewal_premium'
  premiumAmount: Decimal(18,3)           # carried from Policy.issuedPremium
  taxAmount: Decimal(18,3)               # Finance input
  feesAmount: Decimal(18,3)              # Finance input, default 0
  commissionAmount: Decimal(18,3)        # premiumAmount x commissionRatePercent, computed, kept BESIDE the figures
  totalAmount: Decimal(18,3)             # ALWAYS premiumAmount + taxAmount + feesAmount — the commission is NOT in it
  currency: string                       # carried from the policy
  dueDate: DateTime
  status: InvoiceStatus                  # INVOICED (#31 creates here) → COLLECTED → RECONCILED → REMITTED, + EXCEPTION_RAISED/RESOLVED (#32/#39)

Invoice is a WorkflowTransitionService entity (WORKFLOW_TRANSITIONS.Invoice).
#31 CREATES it at the schema @default(INVOICED) — no status write. #32 drives
every subsequent hop through the engine.

InvoiceInstalment n..1 Invoice  # dueDate, collectedAt, remittedAt; the parts come to the invoice to the fils
Receipt        n..1 InvoiceInstalment   # never more than what is left on it
  amount: Decimal(18,3)
  method: string?             # bank_transfer | cheque | card | cash
  paymentChannelId: string?  # #38 — the approved customer PaymentChannel (optional); derives `method`
  receivedAt: DateTime
Remittance      1..1 InvoiceInstalment  # only when the instalment is collected in full
  insurerId: string           # from Policy.insurerId
  amount: Decimal(18,3)       # the instalment's share of the WHOLE premium, computed
  paymentChannelId: string?  # #38 — the approved insurer PaymentChannel (optional)
  remittedAt: DateTime?
ClientFundsLedgerEntry  n..1 Customer   # Part 7.3 — one per money movement
  amount / direction ('in' on receipt, 'out' on remittance)
  reference: string           # 'invoice:<id>' pointer, never free text
PaymentChannel   n..1 Customer | n..1 Insurer   # #38 — approved payment channel
  ownerType: 'customer' | 'insurer'   # exactly one of customerId/insurerId, CHECK-enforced
  channelType: string        # bank_transfer | cheque | card | cash
  label / bankName / accountLast4  # MASKED ONLY — no full account number (Highly Confidential)
  status: 'active' | 'disabled'
ReconciliationException  n..1 Invoice?   # #39 — one non-resolved per invoice (partial UNIQUE)
  insurerStatementAmount / brokerRecordAmount / varianceAmount: Decimal(18,3)
  varianceAmount = insurerStatementAmount − brokerRecordAmount   # EXACT, never rounded away
  status: 'open' | 'investigating' | 'resolved'   # plain string, RECON_EXCEPTION_TRANSITIONS
  raisedByUserId / investigatedByUserId / resolvedByUserId / resolutionNote
```

Endpoints (`ibms-app`): `POST /invoices` (`invoice.create` / Finance);
`POST /invoices/:id/receipt` + `POST /invoices/:id/reconcile`
(`receipt.record` / Finance); `POST /invoices/:id/remittance`
(`remittance.record` / Finance); `GET /invoices?policyId=|customerId=` and
`GET /invoices/:id` (`client-accounting.read` / Finance, Manager, Exec,
Auditor); `GET /client-accounting/ageing?customerId=|asOf=`
(`client-accounting.read`) — the #33 AR / ageing report;
`GET /insurer-accounting/payables?insurerId=|asOf=`
(`insurer-accounting.read`) — the #34 AP / remittance-obligations report;
`POST /payment-channels` + `POST /payment-channels/:id/disable` +
`GET /payment-channels?ownerType=|customerId=|insurerId=|status=`
(`payment-channel.manage` / Finance) — the #38 approved-channel list;
`POST /reconciliation-exceptions/detect` + `.../:id/investigate` +
`GET /reconciliation-exceptions?invoiceId=|status=` + `.../:id`
(`reconciliation-exception.investigate` / Finance) and `.../:id/resolve`
(`reconciliation-exception.resolve` / Finance, Manager) — the #39 bank-recon
variance job + investigate/close path.

## The rules that aren't obvious

*(All of Process 31 below is `ibms-app` product decisions filed via `/brain-gap`
at Part C #31. Part 3.6 says "premium + tax + fees, net of commission, with a
due date"; decision 225 overrules its "net of commission".)*

- **`premiumAmount` is carried from `Policy.issuedPremium`, never an input.** A
  policy with no `issuedPremium` yet (not issued past Process 19) → **422**; you
  cannot bill a premium that has not been bound. Same "carried, never re-typed"
  rule as #28's `estimatedLoss`.
- **`commissionAmount` is auto-derived** — `premiumAmount × commissionRatePercent`,
  where the rate is the one the policy was **placed at**:
  `Recommendation.recommendedQuotation.commissionRatePercent` for the policy's
  Opportunity (the same lookup #22's `commissionRateFor` uses). A policy whose
  quotation captured **no** rate cannot be billed → **422**
  ("capture the rate on the quotation first"). It is not a client input and not
  a stored `Policy` field. When Process 35 (`CommissionAgreement`) is built it
  will supply this rate from the governed table instead of the quotation.
- **`totalAmount` is ALWAYS `premiumAmount + taxAmount + feesAmount`, computed
  server-side** (every step through `money.util.ts`), and the database refuses
  any other. The DTO does **not** accept a
  `totalAmount` field — a caller-supplied total is what lets the figures
  silently disagree (the #28 `netSettlement` lesson).
- **`taxAmount` and `feesAmount` are the only money inputs.** There is no
  governed premium-tax-rate table yet (Jordan's insurance premium levy is not
  encoded anywhere in the system), so Finance supplies the applicable tax per
  invoice. Both are bounded `0 ≤ x ≤ premiumAmount` (a tax or fee larger than
  the premium is a data-entry error). `feesAmount` defaults to `0`.
- **`dueDate` is a required calendar date (`YYYY-MM-DD`)**, today or later, at
  most `INVOICE_MAX_DUE_DAYS_AHEAD` (365, drafted) days ahead. No computed
  default — payment terms vary by client, and a default would drift the
  write-once idempotency check.
- **At most one new-business premium invoice per policy** — a partial
  `UNIQUE ("policyId") WHERE "invoiceType" = 'new_business_premium'` (migration
  `20260902210000`, raw SQL — Prisma can't express a predicate `UNIQUE`), so a
  double-submit cannot bill the client's premium twice
  (`meta/lex/race-safe-invariants.md`). Endorsement / renewal premium invoices
  carry a different `invoiceType` and are **not** constrained. Write-once, #24/
  #28-style: a byte-identical re-`POST` (all five figures + `dueDate` compared)
  returns the existing invoice; any different figure is a **409**; a concurrent
  create hits the index → `P2002` → 409.
- **No maker/checker.** Raising a bill is single-actor Finance work
  (`meta/lex/maker-checker-segregation.md` § "what does NOT trigger this rule").
  The second actor in Finance is at refund approval (#22/#37) and manual
  commission override (#35) — not here.
- **The read is book-wide.** `invoice.create` / `client-accounting.read` are
  Finance / cross-book reporting permissions, so there is no per-owner
  visibility filter (same as `claims-analytics.view`). `GET /invoices` with no
  `policyId`/`customerId` scope is a **400** — a book-wide invoice dump is
  Process 33's ageing report, not this endpoint.
- Audit: one `CREATE Invoice` row — ids + all five figures as fixed 3dp strings
  + the commission rate applied + the due date, no free text (an invoice
  carries none). Reads are not audited (an invoice total is Confidential, not
  Highly Confidential — same tier as `Policy` premium, which #18–21 also do not
  audit on read).

### Collection (Process 32)

*(All `ibms-app` product decisions filed via `/brain-gap` at Part C #32 — Part
3.6 says only "the full Invoice → Collection → Receipt → Reconciliation →
Remittance cycle".)*

- **Every `Invoice` status move goes through `WorkflowTransitionService
  .transition`** — `INVOICED → COLLECTED` (receipt), `COLLECTED → RECONCILED`
  (reconcile), `RECONCILED → REMITTED` (remittance), one hop per endpoint,
  matching `WORKFLOW_TRANSITIONS.Invoice`. The status-conditional `updateMany`
  in the engine is the "one receipt / one remittance per invoice" race gate —
  there is no separate `@unique` on `Receipt.invoiceId` and none is needed.
  The `Receipt` / `Remittance` / `ClientFundsLedgerEntry` artefacts are written
  **after** the transition commits (the #24 `register` pattern): a lost race
  reloads and resumes/409s; a crash between the transition and the artefact
  (`COLLECTED` with no `Receipt`) is a re-entry that writes only the artefact.
- **#32 supports one full-payment receipt per invoice.** `Receipt.amount`
  **must equal `Invoice.totalAmount` exactly** (`compareMoney === 0`) — a
  partial or over payment is a **422**. This is the `money-decimal-jod.md`
  "a reconciliation mismatch is raised as an exception, never silently written
  off" rule applied at the door: the variance / investigation path is Process
  39 (`ReconciliationException`), not a silent short-collect here. Partial
  payments (multiple receipts summing to the total) are a deferred refinement.
- **Reconcile re-derives from the live rows.** `sumMoney(receipts) ===
  totalAmount` is recomputed from the loaded `Receipt` rows at the reconcile
  call — never a stored snapshot (the #16 "re-check the gate at the decision
  point" rule). A mismatch is a 422; an already-`RECONCILED` / `REMITTED`
  invoice is an idempotent 200.
- **The remittance is the whole premium, computed server-side** — by instalment,
  each its own share. Tax and fees stay with the broker (to the tax authority / retained — out of #32
  scope). `insurerId` comes from `Policy.insurerId`; a non-policy invoice
  (`policyId IS NULL`) → 422. The figures are fully deterministic, so a
  re-`POST` is an idempotent no-op — a stored `Remittance` whose amount /
  insurer disagrees is a **409** (never a silent resume). `Remittance.receiptId
  @unique` + `P2002` → 409 backstops a concurrent create.
- **Client-money segregation (Part 7.3).** Every collection books an `in`
  `ClientFundsLedgerEntry` and every remittance an `out` one, each written in
  the **same `$transaction`** as its `Receipt` / `Remittance` (a deliberate
  local exception to the no-`$transaction` convention, same rationale as
  `PolicyRepository.createIssuanceArtifacts`), so a crash can never leave a
  money movement with no matching ledger row. `reference` is an `invoice:<id>`
  pointer.
- **No maker/checker.** Recording a receipt / reconciling / remitting are
  Finance/Collections single-actor duties (`roles-and-segregation-of-duties.md`
  — the Finance maker/checker pair is refunds / write-offs, #22/#37). Moving
  client money out to an insurer is mechanical and non-discretionary
  (`premium − commission`), not an approval.
- Audit: a `CREATE` row for each of `Receipt` / `Remittance` /
  `ClientFundsLedgerEntry` — ids + the amount as a fixed 3dp string + method /
  insurer / direction, no free text; plus the engine's `TRANSITION` rows
  (exactly three across the full cycle). Best-effort (`safeAudit`) — the money
  write has already committed.

### Client Accounting (Process 33)

*(All `ibms-app` product decisions filed via `/brain-gap` at Part C #33 — Part
3.6 says only "an accounts-receivable / ageing report per customer".)*

- **`GET /client-accounting/ageing?customerId=&asOf=`**
  (`client-accounting.read`) returns the AR / ageing report — one row per
  customer with an outstanding balance, each split into `current` / `d1_30` /
  `d31_60` / `d61_90` / `d90_plus` buckets, plus a `totals` row pooling every
  outstanding invoice in scope. **Computed on the fly — no stored aggregate
  table** (the same shape as #30 Claims Analytics; the unscoped `GET /invoices`
  400 message points here).
- **"Outstanding" is structural: an `Invoice` with no collection `Receipt`.**
  #32 records exactly one `Receipt` per invoice for the full total, so a
  receipt means paid in full — there is no partial-payment state to prorate (a
  deferred #32 refinement). An `EXCEPTION_RAISED` invoice with no receipt still
  reads as outstanding (correct — still owed); the #32 crash seam (status
  `COLLECTED`, no `Receipt`) reads as outstanding until the re-entry heals it.
- **`asOf` is the ageing reference date** — a bare `YYYY-MM-DD`, today or
  earlier (a future `asOf` → 422), default today. It is **point-in-time
  correct for the outstanding *set*** with no history table: the query filters
  `Invoice.createdAt < asOf+1d` (did it exist yet) and requires
  `Receipt.receivedAt < asOf+1d` to be `none` (was it still unpaid then) — and
  `Invoice.dueDate` is write-once at #31, so nothing else needs
  reconstructing. An invoice paid between `asOf` and now correctly still shows
  as outstanding-as-at-`asOf`.
- **Buckets are the textbook 30 / 60 / 90-day bands — drafted / unsourced.**
  `<= 0` days overdue is `current`, then 1–30 / 31–60 / 61–90 / over 90
  (`ageingBucketFor`, over `daysOverdue(dueDate, asOf)` on whole UTC calendar
  days). Same drafted status as `INVOICE_MAX_DUE_DAYS_AHEAD` (#31),
  `CLAIM_LARGE_THRESHOLD_JOD` (#23), the #27 follow-up thresholds and the #29
  loss-ratio "period".
- **Book-wide** — `client-accounting.read` is a Finance / cross-book reporting
  perm (`[FINANCE_COLLECTIONS_OFFICER, BRANCH_DEPARTMENT_MANAGER,
  EXECUTIVE_MANAGEMENT, EXTERNAL_AUDITOR]`); no per-owner filter, the optional
  `customerId` just narrows to one client. Rows ordered **worst-first**
  (largest days-overdue, then largest outstanding balance, then customer name
  in a fixed `en` locale). Capped at `AR_AGEING_INVOICE_LIMIT = 5000` (the #30
  `ANALYTICS_POLICY_LIMIT` precedent — `logger.warn` on truncation).
- **No maker/checker** (a read). **Not audit-logged** — an invoice total is
  Confidential, not Highly Confidential: the #31 decision (`GET /invoices` is
  likewise not audited, same tier as the `Policy` premium read). Contrast the
  #30 breakdown, which aggregates HIGHLY_CONFIDENTIAL `Claim` rows and so
  writes a `READ` row.
- Every figure is pooled through `sumMoney` (`money.util.ts`) — a bucket total
  or an `outstandingTotal` is a sum of the invoice totals, never a re-derived
  or averaged figure. No migration, no seed change (`client-accounting.read`
  pre-existed).

### Insurer Accounting (Process 34)

*(All `ibms-app` product decisions filed via `/brain-gap` at Part C #34 — Part
3.6 says only "accounts-payable / remittance obligations per insurer".)*

- **`GET /insurer-accounting/payables?insurerId=&asOf=`**
  (`insurer-accounting.read`) returns the AP report — one row per insurer with
  `outstandingAmount` (what the broker owes it right now), `remittedAmount`
  (paid to date), the counts, and `oldestDaysOutstanding` (how long the oldest
  unremitted obligation has sat), plus a `totals` row. The insurer-side mirror
  of #33; **computed on the fly, no stored aggregate**.
- **The obligation arises at collection, is discharged by the `Remittance`.**
  An **outstanding** obligation is a *collected-but-not-yet-remitted* invoice —
  a `Receipt` exists (the client paid) but no `Remittance` has been recorded
  (#32's `RECONCILED → REMITTED` hop hasn't run). The broker is holding client
  money that belongs to the insurer (Part 7.3). It is **not** read from a
  `Remittance` row — #32 only creates a `Remittance` *after* the transfer, and
  always stamps `remittedAt`, so a `Remittance` row means *settled*.
- **The amount owed per instalment is its share of the whole premium** —
  `computeRemittanceAmount`, which takes the premium and nothing else; exactly #32's `Remittance.amount` and what the
  eventual `Remittance` will carry (tax + fees stay with the broker). Derived
  in the pure builder, never re-typed. The **remitted** side is straight from
  the `Remittance.amount`s.
- **`asOf`** (bare `YYYY-MM-DD`, today or earlier — a future `asOf` → 422;
  default today) makes both sides point-in-time correct: a `Receipt` counts as
  collected when `receivedAt < asOf+1d`, a `Remittance` as remitted when
  `remittedAt < asOf+1d`, and an invoice is *outstanding as at `asOf`* when it
  was collected by then and its `Remittance` (if any) came after. The repo
  filter is one `where` on the `receipts` relation:
  `{ some: { receivedAt: { lt: X } }, none: { remittance: { remittedAt: { lt: X } } } }`
  (the cycle is 1:1:1). Non-policy invoices (`policyId IS NULL`) are skipped —
  no insurer to owe.
- **No ageing buckets** — #34's backlog line is "a query / obligations per
  insurer", not "an ageing query" like #33. A single `outstandingAmount` +
  `oldestDaysOutstanding` (whole UTC days since the earliest unremitted
  `Receipt.receivedAt`, `daysOverdue` reused; `-1` when nothing is
  outstanding). `Insurer.creditTermsDays` (a grace period before the
  remittance is "due") is **not** factored in — a deferred refinement.
- **Book-wide** (`insurer-accounting.read` = `[FINANCE_COLLECTIONS_OFFICER,
  BRANCH_DEPARTMENT_MANAGER, EXECUTIVE_MANAGEMENT, EXTERNAL_AUDITOR]`; the
  optional `insurerId` just narrows). Rows **worst-first** (largest
  days-outstanding, then largest amount owed, then insurer name, fixed `en`).
  Capped at `INSURER_PAYABLES_ROW_LIMIT = 5000` per side (the #30 / #33
  precedent — `logger.warn` on truncation). **No maker/checker** (a read).
  **Not audit-logged** — same Confidential tier / #31 decision as #33.
  Every figure pooled through `sumMoney`. No migration, no seed change
  (`insurer-accounting.read` pre-existed).

### Commission Calculation (Process 35)

*(All `ibms-app` product decisions filed via `/brain-gap` at Part C #35 — Part
3.6 says only "apply the correct commission rate from the agreement table (by
insurer + line)" and "a manual override with a mandatory reason + a separately
logged approval".)*

- **The governed rate table is `CommissionAgreement` — by (insurerId,
  insuranceLine), time-windowed.** `POST /commission/agreements`
  (`commission-rate.manage` — `[COMPLIANCE_OFFICER,
  BRANCH_DEPARTMENT_MANAGER]`, **not Finance**: Finance may *apply* the
  governed rate but "cannot alter commission rate tables without approval",
  `roles-and-segregation-of-duties.md`). A rate change **opens a new window and
  closes the prior open one at the same instant** (`effectiveTo =
  new.effectiveFrom`), both in ONE `$transaction` (`supersedeAndCreateAgreement`
  — the `reviseChain` / `createIssuanceArtifacts` `$transaction` exception). The
  partial `UNIQUE ("insurerId", "insuranceLine") WHERE "effectiveTo" IS NULL`
  (migration `20260903120000`, raw SQL) is the race backstop —
  **AT MOST ONE open window per pair**, `P2002` → 409. `effectiveFrom` may be
  future-dated (a scheduled change) but **not earlier than the window it
  supersedes** (422). A same-rate same-date re-`POST` returns the open window
  (idempotent, no churn).
- **`resolveGovernedRate(agreements, at)` (pure)** — the window whose
  `[effectiveFrom, effectiveTo)` contains `at` (`effectiveFrom` inclusive,
  `effectiveTo` exclusive; an open window has no upper bound). Contiguous
  closed windows + the one-open invariant ⇒ at most one match.
- **`POST /commission/entries` (`commission.calculate` / Finance)** records the
  **one** `CommissionLedgerEntry` per policy (`policyId @unique`, migration
  `20260903120000` — write-once, the #31 Invoice pattern) at the governed rate
  in force for the policy's `(insurerId, insuranceLine)` **at
  `inceptionDate ?? createdAt`** (the rate the business was written at, not the
  rate today). `amount = premium × ratePercent%` via `applyPercentage`; 422 if
  the policy has no `issuedPremium` or no agreement covers the pair at that
  date. The rate is bounded `0..COMMISSION_MAX_RATE_PERCENT` (= 100) so
  `amount ≤ premium`. **No maker/checker** — applying the governed figure is
  mechanical single-actor Finance work (like #31 raising an invoice); the
  maker/checker is on the *override*. Write-once: a re-`POST` with a matching
  governed figure resumes (200), a *different* governed figure (the rate table
  changed after the entry was recorded) → **409** ("recorded once — a
  correction is a manual override"); an already-overridden entry always
  resumes. `#31`'s `commissionAmount` (kept beside the invoice's figures) is
  **NOT** rewired to this table — it stays on the placed-quotation rate; the
  `CommissionLedgerEntry` is the broker's governed commission-earned record
  (reconciling the two is a later concern).
- **The manual override IS a maker/checker pair** (`CommissionLedgerEntry
  .overrideRequestedByUserId <> .overrideApprovedByUserId` — the
  `CommissionLedgerEntry_maker_checker_distinct` CHECK, migration
  `20260826091424`, + `assertDifferentActors`). `POST /commission/entries/:id/
  override` (`commission-override.raise` / Finance) — `{ overrideAmount,
  reason }`, `reason` mandatory (`@MinLength(10)`), `0 ≤ overrideAmount ≤
  premium`. It writes `overrideAmount` (the migration's new nullable column) +
  `isManualOverride` + `overrideReason` + `overrideRequestedByUserId`, and
  **leaves `amount` (the governed figure) untouched** — the override is
  *pending*. Finance may revise a still-pending override freely; once
  **approved** it is write-once (byte-identical resume / 409). `POST .../
  override/approve` (`commission-override.approve` / **Manager**) stamps
  `overrideApprovedByUserId` and **copies `overrideAmount` into `amount`**
  (status-conditional `updateMany` — 0 rows → 409; a different approver on an
  already-approved override → 409; the same one → idempotent; 422 if no
  override is pending; a null requester → 409, the #28 `'' === actor` fix).
  `CommissionLedgerEntryView.effectiveAmount` = `overrideApproved ?
  overrideAmount : amount`; `overridePending` = raised-not-approved.
- Audit: `CREATE CommissionAgreement` (+ `UPDATE` for the superseded window's
  `effectiveTo`), `CREATE CommissionLedgerEntry` (ids + the rate applied +
  amount, no free text), `UPDATE` (override raise) / `APPROVE` (override
  approve) — both carry `overrideReason` **verbatim** (the reason IS the
  "separately logged" requirement, and it is a business justification, not
  personal data — same as #22's `refundAuditSnapshot`). Book-wide reads
  (`GET /commission/agreements` `commission-rate.manage`;
  `GET /commission/entries` + `/:id` `financial-report.view`); a
  `GET /commission/insurers` `{ id, name }` helper for the web add form. **No
  seed change** (all four commission perms pre-existed); `vatAmount` stays `0`
  (VAT on commission is #36's "tax implications" line).

### Commission Reconciliation (Process 36)

*(All `ibms-app` product decisions filed via `/brain-gap` at Part C #36 — Part
3.6 says only "track rate / amount / tax / paid / outstanding / reversed" on
`CommissionLedgerEntry".)*

- **VAT on commission is GOVERNED on `CommissionAgreement`, not a global
  constant.** `CommissionAgreement.vatRatePercent` (migration
  `20260903130000`, `DECIMAL(5,2)`, default `0`) sits next to `ratePercent`:
  `commission-rate.manage` (Compliance / Manager) sets it, Finance only
  applies it (same segregation as the commission rate). `POST
  /commission/agreements` takes an optional `vatRatePercent` (`0..100`, 422
  outside; omitted → `0`); a same-rate re-post is idempotent only if **both**
  `ratePercent` **and** `vatRatePercent` match. The Jordan GST rate on the
  broker's commission income is otherwise unsourced — the field is the
  governed home, its value is a business input.
- **The rate is snapshotted onto the ledger entry at calculate.**
  `CommissionLedgerEntry.vatRatePercent` (same migration) freezes the
  governing agreement's `vatRatePercent` when `POST /commission/entries` runs,
  and `vatAmount = amount × vatRatePercent%` (`computeCommissionVat`,
  `applyPercentage`) is stamped then — no longer `0`. The invariant `vatAmount
  == amount × vatRatePercent%` holds after **every** write: an approved manual
  override recomputes `vatAmount` from `overrideAmount × the frozen rate`
  (`recordOverrideApproval`'s `data`, derived purely from fields the `where`
  already pins — no new race surface), and a later edit to the
  `CommissionAgreement` does **not** disturb a recorded entry.
  `CommissionLedgerEntryView` gains `vatRatePercent`, a non-zero `vatAmount`,
  and `grossAmount = amount + vatAmount` (commission incl. VAT).
- **`status` gets its `outstanding → paid | reversed` lifecycle.**
  `CommissionLedgerEntry` is **NOT** a `WorkflowTransitionService` entity (its
  `status` is a plain string, like `ReconciliationException.status`), but the
  legal moves live in `commission.config.ts`'s `COMMISSION_ENTRY_TRANSITIONS`
  (`outstanding: [paid, reversed]`, `paid: [reversed]`, `reversed: []`) and
  every move validates against it, writes an audit row, and persists via a
  **status-conditional `updateMany`** — never a bare `.status =`
  (`workflow-state-transitions.md` spirit + `race-safe-invariants.md`).
- **`outstanding → paid` is `POST /commission/entries/:id/settle`**
  (`commission.reconcile` — a **new seed perm**, `[FINANCE_COLLECTIONS_OFFICER]`;
  Finance *applies/settles* the governed figure, it is not an approval, so **no
  maker/checker** — same call as #32's remittance). `{ statementAmount,
  paymentReference }`: `statementAmount` **must equal the recorded `amount`
  exactly** (`compareMoney === 0`) — a variance is a **422** pointing at
  Process 39's `ReconciliationException`, never a silent short settle
  (`money-decimal-jod.md` at the door, the #32 rule). A **pending** manual
  override blocks settlement (422 — the amount is not final); a `reversed`
  entry cannot be settled (422). Stamps `status = 'paid'`, `paidAmount =
  amount`, `paidAt`, `paymentReference` (a pointer, not free text). Write-once:
  a re-`POST` with the same figure **and** reference resumes (200), a different
  one is a **409**; the status-conditional `updateMany` `where` re-asserts
  **every** condition the service validated (`race-safe-invariants.md`):
  `status`, the exact `amount` (a concurrent override-approve → clean 0-row
  409), "no pending override" (`OR: isManualOverride false |
  overrideApprovedByUserId not null`), **and** "no Process 22
  `CommissionReversal` on the policy" as a relation filter
  (`policy: { endorsements: { none: { commissionReversal: { isNot: null } } } }`)
  — so a `CommissionReversal` minted concurrently with the settle lands 0 rows
  → 409, not only the pre-check 422. The `outstanding → paid` move is also
  asserted against `COMMISSION_ENTRY_TRANSITIONS` in the service.
- **`{outstanding|paid} → reversed` is driven by Process 22, not an endpoint.**
  When a cancellation / negative `Endorsement` mints a `CommissionReversal` for
  the policy (`calculateAdjustment`), the endorsement service **best-effort**
  calls `CommissionLedgerService.reconcileReversalForPolicy(policyId, actorId)`
  (the #29 `lossRatio.recomputeForPolicy` precedent — only the actual
  transitioner, never fails the endorsement flow, the entry may not exist yet).
  It recomputes `reversedAmount` from **live** rows —
  `computeReversalState({ entryAmount, reversalAmounts })` pools every
  `CommissionReversal.amount` on the policy's endorsements, **caps at `amount`**
  (you cannot reverse more commission than was earned), and `fullyReversed`
  once the pool meets `amount`. It stamps `reversedAmount` / `reversedAt` /
  `reversalReason` (a system-generated pointer to the endorsement) and flips
  `status → reversed` **only when fully clawed back** — a partial cancellation
  leaves `status = 'outstanding'` with a partial `reversedAmount`. A missed
  best-effort call self-heals on the next endorsement, and `settle` re-checks
  the same live gate (422 if any un-reflected reversal exists). `EndorsementModule`
  imports `CommissionModule` (one-way — no cycle).
- Audit: `CREATE`/`UPDATE CommissionAgreement` now carry `vatRatePercent`;
  `CREATE CommissionLedgerEntry` carries `vatRatePercentApplied` + `vatAmount`;
  `settle` writes an `UPDATE CommissionLedgerEntry` (`settlementAuditSnapshot`
  — `paidAmount` + the statement `paymentReference`); the reversal reflection
  writes an `UPDATE` (`reversalAuditSnapshot` — `reversedAmount` + the reason
  verbatim, a business justification like `overrideReason`).
- **No commission-reconciliation summary report** (an AP-style
  outstanding-vs-paid-vs-reversed roll-up by insurer) — that is Financial
  Reporting (#40). The per-entry lifecycle fields + `GET /commission/entries`
  are the #36 deliverable.

### Payment Processing (Process 38)

*(All `ibms-app` product decisions filed via `/brain-gap` at Part C #38 — Part
3.6 says only "record approved payment channels for customers and insurers".)*

- **`PaymentChannel` is a governed reference list, not a workflow entity.**
  `POST /payment-channels` (`payment-channel.manage` — a **new seed perm**,
  `[FINANCE_COLLECTIONS_OFFICER]`) records an approved channel for a customer
  (money **in**, referenced on a `Receipt`) or an insurer (money **out**,
  referenced on a `Remittance`). `ownerType` ∈ `{customer, insurer}` and
  exactly one of `customerId` / `insurerId` is set and matches it — validated
  in the service AND backed by the `PaymentChannel_owner_exactly_one` CHECK
  (migration `20260903140000`). A channel is `active` (= approved, usable) on
  creation; `POST /payment-channels/:id/disable` is a status-conditional
  `updateMany` (`where: { id, status: 'active' }`) — 0 rows → already disabled
  → idempotent. **No maker/checker** — a reference list that moves no money is
  single-actor Finance work (`roles-and-segregation-of-duties.md`;
  `maker-checker-segregation.md` § "What does NOT trigger this rule" — the
  exemption ends the day the channel becomes mandatory or a "release payment"
  step executes a transfer). The two owner FKs are **`ON DELETE RESTRICT`**
  (Prisma's `SET NULL` default would violate the `owner_exactly_one` CHECK on a
  hard delete of the owner — an M06 disposal must remove the channels first).
- **Masked-only — NO full bank account / card number anywhere.**
  `sensitive-data-handling.md` classes bank/card data as Highly Confidential
  (never stored / logged / displayed unmasked, and "a list view showing a full
  bank account number instead of a masked value" is a violation). #38 stores
  `label` + `bankName` + **`accountLast4`** (2–4 digits, `^\d{2,4}$`) and
  nothing else — the DTO has no full-number field, the model stays
  `CONFIDENTIAL`, and the audit snapshot carries `ownerType` / `channelType` /
  `label` / `bankName` / `status` but **never `accountLast4`** (even the
  fragment stays out of the trail). Full-IBAN / SWIFT storage + encryption is a
  deferred refinement.
- **#32's Receipt / Remittance reference a channel — optional but validated.**
  `Receipt.paymentChannelId` / `Remittance.paymentChannelId` (nullable FKs,
  same migration). On `POST /invoices/:id/receipt` an optional
  `paymentChannelId` must be an **`active`** channel with
  `ownerType = 'customer'`, `customerId = invoice.customerId`, and
  `currency = invoice.currency` (else a **422** — `404` on an unknown id), and
  it **derives `Receipt.method`** from `channel.channelType`; a caller-supplied
  `method` that disagrees is a **422** (the "computed, not an input, when it is
  derivable" rule — #28 `netSettlement` / #31 `totalAmount`).
  `POST /invoices/:id/remittance` is the mirror on the insurer side
  (`ownerType = 'insurer'`, `insurerId = policy.insurerId`). **Ordering** (the
  #31 / #28 lesson): the channel id is *loaded* (404-only) up front, but the
  owner / status / currency / method checks run **after** #32's write-once
  resume — so an idempotent retry after the channel was later disabled still
  resumes (200), it does not 422. Keeping it optional means #32's existing
  contract + e2e are unchanged (a hard "must use an approved channel" gate is a
  later tightening). #32's write-once / idempotency comparisons — the
  `existingReceipt` same-check, **both** `finishReceipt` **and** `finishRemittance`
  concurrent same-checks, and both `P2002` resume checks — now compare
  `paymentChannelId` (with `amount` + `insurerId` on the remittance side), so a
  re-`POST` with a different channel is a **409** and the remittance `P2002` /
  concurrent branches are no longer an unconditional "deterministic resume".
- **`Remittance.remittedAt` is unchanged** — #32 already stamps it at
  remittance time; #38 does not add a separate "processed" step. `Receipt.method`
  keeps its `bank_transfer | cheque | card | cash` domain, shared with
  `PaymentChannel.channelType`.
- Audit: a best-effort `CREATE PaymentChannel` row on add, an `UPDATE` on
  disable (`paymentChannelAuditSnapshot`, no `accountLast4`); the #32
  `CREATE Receipt` / `CREATE Remittance` snapshots gain `paymentChannelId` (a
  pointer). Book-wide reads (`payment-channel.manage`), no per-owner filter.
- **Deferred**: no full account number / SWIFT / encryption; no per-owner
  "default channel"; the receipt/remittance channel is optional, not mandatory;
  no channel on refunds (#37) or commission settlement (#36); no bank / gateway
  integration — a `Receipt` / `Remittance` still records that money moved as a
  fact, not an executed transfer. No approval workflow on the channel itself
  (`active`/`disabled` only).

### Bank Reconciliation (Process 39)

*(All `ibms-app` product decisions filed via `/brain-gap` at Part C #39 — Part
3.6 / `money-decimal-jod.md`: "a mismatch must be raised as an exception with
the exact variance amount, never silently written off or rounded away".)*

- **`POST /reconciliation-exceptions/detect`
  (`reconciliation-exception.investigate` / Finance)** runs the variance check
  over a batch of insurer-statement lines: `{ lines: [{ invoiceId,
  insurerStatementAmount }, …] }`. There is **no `InsurerStatement` model** —
  the statement figures are the request input (a "job that takes the statement
  and compares"). Per line: `brokerRecordAmount` = the instalment's share of the
  whole premium (`computeRemittanceAmount`, == #32's `Remittance.amount`); `varianceAmount = computeVariance(statement,
  broker) = subtractMoney(statement, broker)`, **exact, can be ±**. Cap
  `RECON_DETECT_MAX_LINES = 500` (drafted); a duplicate `invoiceId` in the
  batch → 422; an unknown / non-policy invoice is **flagged per-line**
  (`invoice_not_found` / `not_a_policy_invoice`), not thrown, so the rest of
  the batch still processes. Response: `{ lineCount, reconciled,
  exceptionsRaised, results: [{ invoiceId, outcome, varianceAmount?,
  exceptionId? }] }`.
- **A non-zero variance ALWAYS raises a `ReconciliationException`** (`open`,
  the exact `varianceAmount` stored) — never rounded away. A zero variance
  reconciles silently (`outcome: 'reconciled'`, no row). **One non-resolved
  exception per invoice** — the partial `UNIQUE ("invoiceId") WHERE "status" <>
  'resolved' AND "invoiceId" IS NOT NULL` (migration `20260903150000`, raw
  SQL). On detect, an existing open exception with the **same** figures →
  `outcome: 'exception_exists'` (idempotent); **different** figures →
  `outcome: 'conflicting_exception'` (resolve the old one first); a concurrent
  create → `P2002` → resolve/conflict.
- **The exception is the source of truth for the variance; the `Invoice`
  transition is state-gated + best-effort.** `Invoice` IS a
  `WorkflowTransitionService` entity — detect drives `COLLECTED | RECONCILED →
  EXCEPTION_RAISED` through the engine (the only two `→ EXCEPTION_RAISED`
  sources in `WORKFLOW_TRANSITIONS.Invoice`). For any **other** invoice state
  (`INVOICED`, `REMITTED`, already `EXCEPTION_*`) the exception is still
  recorded (that IS the "never written off" guarantee), just with **no** engine
  transition; a failed transition is a `logger.error`, not a throw.
- **`ReconciliationException.status` is a plain string** (the
  `CommissionLedgerEntry.status` pattern — NOT a `WorkflowTransition` entity).
  `RECON_EXCEPTION_TRANSITIONS` (`open: [investigating, resolved]`,
  `investigating: [resolved]`, `resolved: []` — an investigation step is
  optional); every move validates against it + persists via a
  status-conditional `updateMany`.
- **`POST /reconciliation-exceptions/:id/investigate`
  (`reconciliation-exception.investigate`)** — `open → investigating`, stamps
  `investigatedByUserId` (a claim, so already-`investigating` is an idempotent
  200 regardless of who; already-`resolved` → 422).
- **`POST /reconciliation-exceptions/:id/resolve`
  (`reconciliation-exception.resolve` / Finance, **Manager**)** — `{
  resolutionNote (mandatory `@MinLength(10)`, logged **verbatim** — the reason
  IS the "closure path", a business justification like #35's `overrideReason`),
  resumeInvoiceAs? }`. `{open|investigating} → resolved` (+ `resolvedAt` /
  `resolvedByUserId`). **NO figure is adjusted** — the `varianceAmount` stays
  recorded on the exception (the whole point of "never a silent write-off").
  Then, when the parent `Invoice` is mid-exception (`EXCEPTION_RAISED` or
  `EXCEPTION_RESOLVED`), the engine drives it `EXCEPTION_RAISED →
  EXCEPTION_RESOLVED → RECONCILED` (or just the last hop on a crash
  re-entry that finds it already at `EXCEPTION_RESOLVED`). `resumeInvoiceAs`
  can only be **`RECONCILED`** — the engine map also allows
  `EXCEPTION_RESOLVED → REMITTED`, but resuming straight there would land a
  terminal-state invoice with **no `Remittance` row and no `out`
  `ClientFundsLedgerEntry`** (both are minted only inside `POST
  /invoices/:id/remittance`'s `$transaction` — Part 7.3 client-money trace),
  so `resolve` returns the invoice to `RECONCILED` and Finance completes the
  cycle with a normal remittance call. `resumeInvoiceAs` is **required** when
  the invoice is mid-exception (422 if omitted), ignored otherwise; the
  resume re-reads between the two hops so a concurrent `resolve` that already
  carried the invoice on is a clean no-op, not a same-state engine error.
  **Ordering**: the invoice hops run BEFORE `recordResolution` so a
  crash before the exception write is a clean retry. Idempotent re-`resolve`
  with the same note → 200; a different note → 409.
- **No maker/checker.** Reconciling the cycle is single-actor Finance work
  (`roles-and-segregation-of-duties.md` — the Finance maker/checker pair is
  refunds / overrides); `investigate` (Finance) and `resolve` (Finance /
  Manager) being distinct perms is the natural segregation, not a hard control.
- Audit: `CREATE ReconciliationException` (the three figures as fixed 3dp
  strings + ids + status, no free text), `UPDATE` on investigate (the
  investigator) and on resolve (`resolutionNote` verbatim + `resolvedByUserId`
  + `resumeInvoiceAs`); plus the engine `TRANSITION` rows on the `Invoice`.
  Book-wide reads. **No seed change** (`reconciliation-exception.investigate`
  `[FINANCE]` / `.resolve` `[FINANCE, MANAGER]` pre-existed).
- **Deferred**: no `InsurerStatement` model / statement audit trail; the
  broker record is always the deterministic `premium − commission`, not the
  actual `Remittance.amount` (they are equal by #32's construction); no
  ageing / dashboard of open exceptions; `resolve` cannot itself correct a
  figure (a genuine broker-record correction is a manual / #40 concern);
  no automatic detection sweep (there is no statement data source to sweep);
  **`resumeInvoiceAs` cannot be `REMITTED`** — re-allowing it needs
  `resumeInvoice` to mint the `Remittance` + `out` `ClientFundsLedgerEntry`
  the way `POST /invoices/:id/remittance` does, or the client-money trace
  Part 7.3 guarantees is broken; until then Finance resumes at `RECONCILED`
  and remits normally.

### Financial Reporting (Process 40)

*(The backlog line for #40 has **no checkboxes** — it reads only "Financial
Reporting — dashboard D in Part E". "Dashboard D" is Part E's **Financial
Dashboard**: "receivables and ageing, payables to insurers, commission income
and outstanding commission, profitability by client segment / line". The
backend consolidates the pieces that already exist and adds the two that do
not; the Part E deliverable is the dashboard UI + its filters. All `ibms-app`
product decisions filed via `/brain-gap` at Part C #40.)*

- **`GET /financial-report/summary?asOf=`** (`financial-report.view` —
  `[FINANCE_COLLECTIONS_OFFICER, BRANCH_DEPARTMENT_MANAGER,
  EXECUTIVE_MANAGEMENT, EXTERNAL_AUDITOR]`, the **same perm** `GET
  /commission/entries` already uses — **no seed change**) returns the
  consolidated summary: `{ asOf, currency: 'JOD', receivables, payables,
  commission, profitability }`. **Computed on the fly — no stored aggregate**
  (the #30 / #33 / #34 shape). Book-wide (the perm is cross-book reporting);
  **no maker/checker** (a read).
- **`receivables`** is #33's `buildReceivablesAgeing(...).totals` verbatim —
  `outstandingTotal` + the five ageing buckets + `invoiceCount` /
  `customerCount`. **`payables`** is #34's `buildInsurerPayables(...).totals`
  verbatim — `outstandingAmount` / `remittedAmount` + counts + `insurerCount`.
  The service calls `ClientAccountingService` / `InsurerAccountingService`
  directly (so the truncation `logger.warn`s still fire) and passes `asOf`
  through — a future `asOf` → **422** (`parseHistoricalInstant`), default
  today. These two sections are **point-in-time at `asOf`**.
- **`commission`** is the new roll-up over `CommissionLedgerEntry`
  (`buildCommissionRollup`, pure) — the "AP-style outstanding-vs-paid-vs-reversed
  roll-up by insurer" #36 deferred here. Per entry: `earned = amount` (the
  *effective* commission — `amount` holds the governed figure on a fresh /
  pending-override entry and the override once approved, the
  `deriveLedgerEntryView` `effectiveAmount` rule), `paid = paidAmount ?? 0`,
  `reversed = reversedAmount ?? 0`, **`outstanding = max(0, amount − paid −
  reversed)`** — floored at 0 per entry. The floor matters because a
  reconciled-then-clawed-back entry is a legal #36 / #22 state: `settle` stamps
  `paidAmount == amount`, then a Process 22 cancellation stamps `reversedAmount`
  (0 < x ≤ amount) on the still-`paid` entry (and flips it to `reversed` on a
  *full* clawback — `paidAmount` is not cleared). Without the floor that entry's
  `outstanding` would be `−reversedAmount` — a negative "still collectible",
  which drags the pooled total down and inverts the worst-first sort. **So the
  strict identity `earned == paid + outstanding + reversed` holds ONLY for
  entries with no paid+reversed overlap** (the normal case); `netEarned =
  earned − reversed` is the recognised commission income after clawbacks — use
  that, not `earned`, as the "income" figure. Also `vat` (Σ `vatAmount`) and
  `gross = earned + vat` are on the **gross** `earned` (a reversal's VAT
  treatment is a #36 / tax concern, not netted here — a deferred edge),
  `entryCount`, and `byInsurer[]` (the same `CommissionRollupFigures` per
  `policy.insurerId`, worst-first — largest `outstanding`, then `earned`, then
  name; the book totals pool the exact per-entry values the rows do). Every
  figure through `money.util.ts`. **Current-state** (the commission ledger is
  not time-versioned) — `asOf` does not constrain it.
- **`profitability`** is the new "by client segment / line" section
  (`buildProfitability`, pure). Every **written** policy (status past
  `PLACEMENT_CONFIRMED` — the #30 `ANALYTICS_WRITTEN_POLICY_STATUSES` list, a
  cancelled / expired policy still contributes its full written premium) is
  grouped by `insuranceLine` (`byLine`) and by `Customer.customerType`
  (`bySegment` — `CORPORATE` / `INDIVIDUAL`). Per group: `premiumWritten`
  (Σ `issuedPremium ?? requestedPremium`), `claimsPaid` (Σ net settlement of
  the group's SETTLED / CLOSED claims), `commissionEarned`
  (Σ `entry.amount − entry.reversedAmount`, net of clawback), and
  **`netPosition = premiumWritten − claimsPaid − commissionEarned`** — the
  backlog line's literal "premium − claims − commission" (a drafted
  interpretation: for a *broker* the P&L driver is `commissionEarned`, but the
  backlog wording is the book's underwriting result, so that is what the field
  returns; it can be negative). Rows worst-first (smallest / most-negative
  `netPosition`). **Current-state.**
- **The profitability section aggregates SETTLED / CLOSED `Claim` net
  settlements (HIGHLY_CONFIDENTIAL)** — so, exactly like #30 Claims Analytics,
  the service writes a **best-effort `READ` audit row**
  (`entityType: 'FinancialReport'`, `entityId: 'summary'`, `afterValue` =
  `asOf` + counts only, never a figure or a name; `isSensitiveDataAccess` when
  a settled claim contributed). Contrast #33 / #34, which are Confidential-tier
  and not audited. All four reads run under one `Promise.all`; each section is
  capped at `FINANCIAL_REPORT_ROW_LIMIT = 5000` (`logger.warn` on truncation).
- **No migration, no seed change.** `financial-report.view` was seeded in
  `a440c1b`.
- **Deferred**: the `asOf` / line / insurer / branch / language **filters**
  and the dashboard UI are Part E; commission + profitability are current-state
  only (no point-in-time reconstruction); `netPosition` is a drafted metric
  (no CBJ / Part-3.6 profitability definition); no CSV / export; no
  cross-currency handling (JOD only, the `money.util.ts` / #30 / #33 / #34
  assumption); the aggregation is in-memory (`findMany` + JS grouping), fine at
  a broker's book size, capped.

## Where the code lives

- `apps/api/src/modules/finance/finance.config.ts` — `computeInvoiceFigures`,
  `invoiceFiguresMatch`, `deriveInvoiceView`, the audit snapshots, the drafted
  `INVOICE_MAX_DUE_DAYS_AHEAD` / `NEW_BUSINESS_PREMIUM_INVOICE_TYPE`;
  `computeRemittanceAmount`, `RECEIPT_METHODS`; `buildReceivablesAgeing`,
  `daysOverdue`, `ageingBucketFor`, `AR_AGEING_BUCKET_KEYS`,
  `AR_AGEING_INVOICE_LIMIT` (#33).
- `apps/api/src/modules/finance/client-accounting.service.ts` +
  `client-accounting.controller.ts` — the #33 ageing report
  (`GET /client-accounting/ageing`);
  `apps/api/src/repositories/invoice.repository.ts` gains
  `loadOutstandingReceivables`.
- `apps/web/app/(app)/client-accounting/page.tsx` +
  `apps/web/lib/client-accounting/ageing-api.ts` — the "Client accounting"
  screen.
- `apps/api/src/modules/finance/insurer-accounting.service.ts` +
  `insurer-accounting.controller.ts` — the #34 payables report
  (`GET /insurer-accounting/payables`); `finance.config.ts` gains
  `buildInsurerPayables` + `INSURER_PAYABLES_ROW_LIMIT`;
  `invoice.repository.ts` gains `loadInsurerObligations` /
  `loadInsurerRemittances`.
- `apps/web/app/(app)/insurer-accounting/page.tsx` +
  `apps/web/lib/insurer-accounting/payables-api.ts` — the "Insurer accounting"
  screen.
- `apps/api/src/modules/commission/` — Process 35: `commission.config.ts`
  (`resolveGovernedRate`, `computeCommissionAmount`, the views, the audit
  snapshots, `COMMISSION_MAX_RATE_PERCENT`), `commission-agreement.service.ts`
  (the rate table), `commission-ledger.service.ts` (`calculate` + the
  override maker/checker), `commission.controller.ts`;
  `apps/api/src/repositories/commission.repository.ts`
  (`supersedeAndCreateAgreement` `$transaction`, `findAgreementsForPair`,
  `recordOverrideRaise` / `recordOverrideApproval`).
  `packages/db/prisma/migrations/20260903120000_add_commission_calculation/` —
  the partial `UNIQUE` on the open agreement, `CommissionLedgerEntry.policyId
  @unique`, the `overrideAmount` column.
- Process 36: `commission.config.ts` gains `computeCommissionVat`,
  `computeReversalState`, `COMMISSION_ENTRY_TRANSITIONS` /
  `isCommissionEntryTransition`, `settlementAuditSnapshot` /
  `reversalAuditSnapshot`; `commission-ledger.service.ts` gains `settle` +
  `reconcileReversalForPolicy`; `commission.repository.ts` gains
  `recordEntrySettlement` / `recordEntryReversal` /
  `findCommissionReversalAmountsForPolicy`;
  `apps/api/src/modules/endorsement/endorsement.service.ts` calls
  `reconcileReversalForPolicy` best-effort after a `CommissionReversal`.
  `packages/db/prisma/migrations/20260903130000_add_commission_reconciliation/`
  — `CommissionAgreement.vatRatePercent`, `CommissionLedgerEntry.vatRatePercent`
  + `paidAmount` / `paidAt` / `paymentReference` / `reversedAmount` /
  `reversedAt` / `reversalReason`. **Seed: +`commission.reconcile`
  `[FINANCE_COLLECTIONS_OFFICER]`.**
- `apps/web/app/(app)/commission/page.tsx` +
  `apps/web/lib/commission/commission-api.ts` — the "Commission rates" screen
  (a VAT % column + input at #36);
  `apps/web/components/policy/CommissionSection.tsx` — the per-policy
  calculate / override / approve / **reconcile** block on the opportunity
  detail screen (VAT + gross + paid/reversed detail at #36).
- `apps/api/src/modules/finance/invoice.service.ts` — the #31 create/get/list
  orchestration.
- `apps/api/src/modules/finance/collection.service.ts` — the #32 cycle
  (`recordReceipt` / `reconcile` / `recordRemittance`).
- `apps/api/src/repositories/invoice.repository.ts` — `Invoice` + cycle reads,
  the `recordReceiptWithLedger` / `recordRemittanceWithLedger` `$transaction`
  writes.
- `packages/db/prisma/migrations/20260902210000_add_premium_billing_invoice/` —
  the `invoiceType` column + the partial `UNIQUE`. #32 needs no migration.
- `apps/web/components/policy/FinanceSection.tsx` — the "Billing" block on the
  opportunity detail screen (raise + the three cycle actions).
- Process 38: `apps/api/src/modules/finance/payment-channel.service.ts` +
  `payment-channel.controller.ts` + `repositories/payment-channel.repository.ts`
  — the approved-channel list; `finance.config.ts` gains
  `derivePaymentChannelView` / `paymentChannelAuditSnapshot` /
  `PAYMENT_CHANNEL_OWNER_TYPES` / `ACCOUNT_LAST4`; `collection.service.ts` gains
  `resolveReceiptChannel` / `resolveRemittanceChannel` and threads
  `paymentChannelId` through `finishReceipt` / `finishRemittance` /
  `invoice.repository.ts`'s two `$transaction` writes.
  `packages/db/prisma/migrations/20260903140000_add_payment_channels/` — the
  `PaymentChannel` table + the `owner_exactly_one` CHECK + the two nullable
  FK columns. **Seed: +`payment-channel.manage` `[FINANCE_COLLECTIONS_OFFICER]`.**
  `apps/web/app/(app)/payment-channels/page.tsx` +
  `apps/web/lib/finance/payment-channel-api.ts` — the "Payment channels" screen.
- Process 39: `apps/api/src/modules/finance/reconciliation.service.ts` +
  `reconciliation.controller.ts` (`@Controller('reconciliation-exceptions')`) +
  `repositories/reconciliation.repository.ts` — the variance check + the
  investigate / resolve path; `finance.config.ts` gains `computeVariance`,
  `RECON_EXCEPTION_TRANSITIONS` / `isReconExceptionTransition`,
  `deriveReconExceptionView` / `reconExceptionAuditSnapshot` /
  `reconExceptionUpdateAuditSnapshot`, `RECON_DETECT_MAX_LINES` /
  `RECON_INVOICE_RESUME_STATUSES`.
  `packages/db/prisma/migrations/20260903150000_add_bank_reconciliation/` — the
  `raisedByUserId` / `resolvedByUserId` / `resolutionNote` columns, the two
  plain indexes, and the partial `UNIQUE ("invoiceId") WHERE "status" <>
  'resolved'` (raw SQL). **No seed change** (`reconciliation-exception.investigate`
  `[FINANCE]` / `.resolve` `[FINANCE, MANAGER]` pre-existed).
  `apps/web/app/(app)/bank-reconciliation/page.tsx` +
  `apps/web/lib/finance/reconciliation-api.ts` — the "Bank reconciliation" screen.
- Process 40: `apps/api/src/modules/finance/financial-report.service.ts` +
  `financial-report.controller.ts` (`@Controller('financial-report')`) +
  `repositories/financial-report.repository.ts` (`loadCommissionRollupEntries`
  / `loadProfitabilityPolicies` — book-wide, capped). `finance.config.ts` gains
  `buildCommissionRollup` / `buildProfitability` (+ their row / section types),
  `FINANCIAL_REPORT_ROW_LIMIT`, `PROFITABILITY_GROUP_BY`. The service composes
  #33's `ClientAccountingService` + #34's `InsurerAccountingService` totals
  with the two builders and writes the best-effort `READ` audit row. **No
  migration, no seed change** (`financial-report.view` pre-existed).
  `apps/web/app/(app)/financial-report/page.tsx` +
  `apps/web/lib/finance/financial-report-api.ts` — the "Financial report"
  screen.

## Out of scope for this file

refunds (#37, covered under `policy-lifecycle.md`'s endorsement section). Every
Domain D process (31–40) now has its own section above.
