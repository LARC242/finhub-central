# FinHub Cloud Migration — Detailed Record & Relationship Audit (Phase 2)

**Audit date:** 2026-12-02  
**Repository:** `LARC242/finhub-central`  
**Audited ref:** `cloud-migration/audit-foundation`  
**Source:** `index.html`, v430, blob `54ca70a25aa93e3afb61c861232be9cab46f8ef0`  
**Scope:** Targeted source tracing of primary record creation, update, deletion, linking, balance posting, statement import, backup validation and ID generation. Static inspection only; no live browser state or user financial data accessed. No application code changed.

## 1. Executive findings

Phase 2 expands the Phase 1 inventory into concrete record-level relationships and workflow rules.

Key conclusions:

1. **Transactions are not independent rows.** A transaction may be linked to an account, destination account, debt-payment record, scheduled bill, original refund/reversal transaction, statement row/group and/or household settlement.
2. **Balances are materialized values.** Account balances are updated when workflows post ledger activity. A cloud implementation must preserve the existing posting and inverse-posting rules or deliberately replace them with a tested ledger-derived balance model. It must not mix the two.
3. **A number of workflows already enforce atomic-like behaviour in the browser**, but this is implemented as coordinated JavaScript mutations and compensating reversals, not database transactions. Cloud operations must make the complete domain command atomic.
4. **ID generation is heterogeneous.** The shared transaction ID helper checks collisions only against current transaction IDs. Several account, calendar, joint-bill and older transaction creation paths still use timestamps or timestamp-plus-random suffixes. The helper does not enforce uniqueness across other record types.
5. **The backup validator is useful but not a complete migration validator.** It hard-fails duplicate account, transaction and debt-payment IDs and malformed core records, while many broken relationships are warnings. It does not validate every relationship discovered in the source.
6. **The current data format mixes dollar-valued decimal numbers with integer-cent fields.** Some workflows use integer cents for exact comparisons and allocations; account balances and many record amounts remain dollar numbers rounded to two decimals.
7. **Legacy compatibility is intentional.** Calendar payment links, debt payment links, recurring occurrences, household settlements and savings migration all retain legacy or duplicate link representations. A cloud schema must preserve these until a controlled migration proves that they can be retired.

## 2. Record dictionary — observed fields and confidence

This is a source-derived field dictionary for the paths inspected. It is not a promise that each record always has every field. Optional properties, historical records, import extensions and migration-added fields exist. Fields marked “workflow-specific” must be retained even if not present on every record.

### 2.1 Account

**Collection:** `state.accounts[]`

Observed asset account creation fields:
- `id`
- `name`
- `type`
- `individualType`
- `balance`
- `interestRate`
- `hidden`
- `archived`

Other code reads account metadata including:
- `paymentMethod` (debt-payment principal defaults/custom behaviour)
- `actualBalance` (statement balance / close snapshot reference)
- `isArchived` (legacy compatibility check in savings account selection)
- `archived`, `hidden`, `type`, `individualType`, `name`, `balance`

**Relationship:** Account IDs are referenced by transaction `accountId`, internal-transfer `transferToAccountId`, debt-payment `accountId` and `fundingAccountId`, calendar bill `accountId` and `debtAccountId`, savings-fund `linkedAccountId`, statement batches/groups and other reserve records.

**Important limitation:** The inspected asset account editor is not the complete account schema and does not create debt accounts. Debt-account creation/edit fields need a separate field-level pass.

### 2.2 Transaction

**Collection:** `state.transactions[]`

Common manual creation fields:
- `id`, `date`, `desc`, `vendor`, `type`, `category`, `subcategory`
- `amount`, `accountId`, `source`

Observed workflow extensions include:
- Internal transfer: `transferToAccountId`
- External transfer compatibility: `externalTransferDirection`
- Debt payment: `debtPaymentId`, `debtAccountId`, `debtPrincipalAmount`, `debtInterestAmount`, `debtBalanceSignBefore`, `paymentType`
- Calendar payment: `calendarBillId`, `scheduledMatchStatus`
- Refund: `refundOfTransactionId`, `refundKind`, `refundOriginalCategory`
- Reversal: `reversalOfTransactionId`, `reversalOriginalType`, `reversalOriginalSource`, `isReversal`
- Statement import: `bankDescription`, `statementMatchId`, `reconciledAt`, `statementDescription`, `source`
- Statement matching: `statementMatchGroupId`, `statementMatchDescription`, `statementMatchNeedsReview`
- Transfer reconciliation: `transferStatementMatches[]`, `transferAddedSideAccountId`, `transferAddedSideRowId`, `transferAddedSideDirection`, `transferMergedEntries[]`
- Household settlement: `jointSettlementMonth`, `jointSettlementBillIds[]`, `jointSettlementAllocations[]`, `splits[]`
- Other workflow flags include `reconciledDuplicate` and candidate/match-review fields.

**Update rule:** Transaction edits reverse the prior balance effect, apply the replacement record's effect, and retain the original transaction ID. Linked calendar/debt payment records are updated or validated with the transaction. Split expense editing has additional eligibility and allocation-total checks.

**Delete rule:** Deletion is blocked for statement-reconciled or review-linked transactions, transactions with dependent refunds/reversals, and certain inconsistent debt-payment links. When allowed, the operation reverses account/debt balance effects, removes related debt-payment records, updates calendar payment links, and removes the transaction.

### 2.3 Calendar bill / scheduled item

**Collection:** `state.calendarBills[]`

Observed creation fields:
- `id`, `date`, `desc`, `vendor`, `category`, `subcategory`, `type`
- `amount`, `amountMode`, `amountConfirmed`, `accountId`, `recurring`, `paid`

Debt-specific:
- `debtAccountId`, `principalAmount`

Recurring series/occurrence fields:
- `recurrenceRootId`, `recurrenceAnchorDate`, `recurrenceGenerated`, `recurrenceSlotDate`

Payment state/link fields observed:
- `paymentTransactionIds[]`
- `linkedTransactionId`
- `paymentHistoryManaged`
- `paidAmountCents`, `remainingAmountCents`, `overpaidAmountCents`
- `paymentStatus`
- `paymentLinkRepairs[])

Household-settlement extension:
- `householdSettlementManaged`
- `householdSettlementAllocations[])

**Link ownership rule:** A transaction may be found through a bill's stored transaction ID list, its singular legacy link, or its own `calendarBillId`. A valid payment must have exactly one owning bill, expected transaction type, positive amount, an asset funding account, and (for debt bills) the expected debt account. Refunds, reversals and duplicate/reconciled-duplicate records are not accepted as valid payment settlement rows.

**Settlement rule:** Payment totals are computed after subtracting linked reversals. A five-cent tolerance is used when deciding whether the scheduled amount is matched. Missing or invalid links produce a needs-review state rather than silently marking the bill paid.

**Deletion/edit implication:** A bill is not merely a recurring date and amount. Its occurrence identity and payment history must survive edits, unpay actions and recurrence generation. Editing a generated occurrence changes that occurrence without rewriting the entire recurring root.

### 2.4 Debt payment

**Collection:** `state.debtPayments[]`

Observed fields:
- `id`
- `accountId` (liability account)
- `fundingAccountId` (asset account)
- `transactionId`
- `date`, `desc`
- `amount`, `principalAmount`, `interestAmount`
- `paymentType`
- `fundedFromPreviouslyBudgetedSavings`
- `source`
- `debtBalanceSignBefore`

**Dual-record rule:** A dedicated debt payment is represented by both a debt-payment record and a ledger transaction. The transaction stores `debtPaymentId`, `debtAccountId`, `debtPrincipalAmount`, `debtInterestAmount`, `debtBalanceSignBefore` and `paymentType`. The two records must agree on amount, principal split, liability account and funding account.

**Posting rule:** The funding asset account is reduced by the total payment; the debt liability is reduced by principal only. Interest is separately represented in the payment split/reporting. The liability sign before posting is retained so the inverse can restore a positive- or negative-represented liability correctly.

**Conversion rule:** Converting a bank-paid Expense to a Debt Payment preserves the original transaction ID and cash movement. It changes the classification and adds the linked debt-payment record; it must not insert a second cash transaction.

**Reversal rule:** A debt-payment reversal restores principal and funding cash using its own reversal workflow and optional original-payment link. Original payments with linked reversals cannot be edited/deleted until those reversals are resolved.

### 2.5 Statement reconciliation

**Container:** `state.statementReconciliation`

Observed structure:
- `batches[]`: archived batch metadata
- `activeBatch`: current in-progress batch, with `batchId`, `accountId`, `startDate`, `endDate`, `rows[]`, statement end date, opening/closing balances and `updatedAt`
- `groups[]`: match groups with `id`, `accountId`, `direction`, `bankRows[]`, `transactionIds[]`, `total`, `matchedAt`, `active`

Statement row fields are richer than the summary above and include status, row ID, bank description/date/amount/type, imported type/classification, account ID, duplicate/import flags, and match links such as `matchedTransactionId`, `matchedTransactionIds[]`, `matchedGroupId`. The full parser-normalization row schema is still open.

**Matching rule:** Reconciliation updates both sides of the relationship: statement row status/link metadata, transaction match metadata, and group records. Internal transfers may have match metadata for both account sides.

**Undo rule:** Statement-batch undo removes imported transactions and reverses their postings, clears match metadata from existing transactions, deactivates groups, and returns affected statement rows to pending. For debt-payment imports it explicitly reverses the separately posted principal and removes the linked debt-payment record.

### 2.6 Joint household bill

**Collection:** `state.jointBills[]`

Observed fields:
- `id`, `ym`, `name`, `classification`
- `amount` (stored household total where linked Calendar logic infers the household total)
- `splitPct`, `dueDate`, `notes`, `linkedCalendarBillId`

The user-facing amount may be their share while the stored amount is the implied household total. Settlement calculations apply the split percentage. A linked Calendar bill can influence the monthly amount and due-date context.

**Adjustments:** `state.jointAdjustments[]` records use `id`, `ym`, `billId`, `billName`, `type`, and amount-cent fields. Reversal/void metadata is also used.

### 2.7 Household settlement

Observed state collections:
- `householdSettlements[]`
- `householdSettlementCreditEvents[]`
- `jointExpenseMappings` (object keyed by transaction/allocation mapping context)
- `jointMetaData` (month-keyed totals and notes)
- `jointAdjustments[]`

Settlement allocations include settlement ID, joint bill ID and amount in cents. Credit events reference settlement and joint bill IDs, with event type, amount cents and reversal/void status.

**No-duplicate-cash rule:** Household settlement allocation/reconciliation must not create a second bank transaction when the e-Transfer transaction already exists. The source explicitly treats household settlement records as allocations/credits layered onto the ledger transaction, not additional cash movements.

### 2.8 Savings funds and reserve records

#### Legacy sinking bucket
Observed fields include:
- `id`, `name`, `accountId` / `linkedAccountId`
- `balance`, `targetBal`, `targetDate`, `monthly`
- `splitMode`, `split[]`, `history[]`, `archived`
- linked planner item IDs and/or `linkedZbbItemId`

#### Unified savings fund
Observed fields include:
- `id`, `legacyBucketId`, `legacyPlannerItemIds[]`, `name`
- `classification`, `linkedAccountId`, `balanceMode`
- `balanceCents`, `targetCents`, `targetDate`, `monthlyCents`
- `splitMode`, `split[]`, `history[]`, `status`
- `createdAt`, `modifiedAt`, `legacyRefs`

Migration deliberately does not merge planner-only rows based on similar names. Explicit links/IDs determine whether two records represent one fund.

#### Variable expense reserve
`variableExpenseReserveLedger` stores `version`, `startPeriod` and `openingOverrides{}`.

#### Variable bill cash reserve
`variableBillCashLedger.items[itemId]` contains:
- `accountId`
- `openingBalance`
- `allocations[]`
- `releases[]`
- `startDate`

The source comments make the accounting distinction explicit: planner funding is a forecast; a real reserve is only recorded after the user confirms money has actually been transferred into the selected asset account. Virtual allocation records must not themselves post bank cash movements.

### 2.9 Budget template and tracking

- `zbbTemplates[period]`: period-keyed template; groups include `incomes[]`, `bills[]`, `variable[]`, `debts[]`, `savings[]`; later paths use `variableBills[]`.
- Planner item IDs are reused to connect month-specific allocations, savings funds, and tracking.
- `zbbTracking[period][itemId]`: per-item tracking values such as contribution/reserved fields.
- `zbbPoolTracking[period][cycle]`: per-paycheque variable-pool tracking.
- Close snapshots retain planned allocation data separately from actual ledger activity. The close code explicitly says actuals are not attributed to pay periods until explicit pay-period boundaries and transaction attribution are supported.

A relational migration must preserve period keys, item IDs, cycle keys and the difference between planned amounts, tracking values, reserve balances and actual transactions.

## 3. ID generation audit

### 3.1 Shared transaction generator

`generateUniqueTransactionId(prefix = 'tx')` builds IDs as:

`<prefix>_<base36 timestamp>_<random base36 fragment>`

It checks uniqueness against the current `state.transactions[]` IDs only. It does not check IDs in accounts, calendar bills, debtPayments, joint bills, statement batches, savings funds or other collections. The check is suitable as a client-side collision guard for transactions, not a global primary-key strategy.

### 3.2 Other observed generators

| Record / purpose | Observed pattern | Risk |
|---|---|---|
| Asset account | `Date.now().toString()` | Same-millisecond creates can collide; no collection uniqueness guard |
| Joint bill | `Date.now().toString()` | Same risk |
| Rolled-over joint bill | timestamp string + short random base36 suffix | Low but non-zero collision risk; no uniqueness check shown |
| External transfer legacy path | `Date.now().toString()` | Bypasses shared transaction generator |
| Statement-import transaction | `tx_stmt_<timestamp>_<random>` | No explicit collision loop |
| Statement-import debt payment | `dp_stmt_<timestamp>_<random>` | No explicit collision loop |
| Dedicated debt payment | `dp_<timestamp>_<random>` | No explicit collision loop |
| Calendar debt payment | shared transaction helper for transaction, generated payment ID for debt-payment record | Different namespaces; payment ID uniqueness not explicitly checked |
| Sinking bucket | `sfb_<timestamp>_<random>` | No explicit collection-level collision check shown |
| Statement batch | `stmt_batch_<timestamp>_<random>` | No explicit collision loop shown |
| Integrity exception/event | timestamp + current array length | Concurrent writers can produce collisions if generated from stale state |
| Joint allocation | `joint_alloc_<billId>_<generated allocation ID>` | Inherits helper's transaction-collection-only collision scope |
| Savings fund | deterministic `fund_<bucketId>` / `fund_planner_<itemId>` | Stable derived IDs; uniqueness depends on source identity |

**Migration requirement:** Preserve every legacy ID exactly during import. Introduce a cloud-side primary key strategy for newly created records, but keep legacy IDs as immutable external/source identifiers or map them through a migration table. Enforce uniqueness within each entity type and validate all references. Do not rewrite IDs in place without a complete reference rewrite and rollback plan.

## 4. Financial posting and atomic command requirements

### 4.1 Internal transfer

One transaction stores source `accountId` and destination `transferToAccountId`. `applyInternalTransferBalanceEffect` validates positive cents, distinct existing accounts, then reduces the source and increases destination using integer cents. Editing reverses the old effect and applies the new effect; failure attempts to restore the prior state.

**Cloud command boundary:** create/edit/delete transfer, transfer transaction row, and both account balance postings must commit or roll back together.

### 4.2 Ordinary income/expense

`applyTransactionBalanceEffect` uses transaction type and account type to post the appropriate account delta. Transaction deletion applies the inverse before removing the row. A cloud design must decide whether account balance is:
- a materialized balance updated in the same transaction as ledger writes; or
- derived from opening balance plus immutable ledger entries.

Do not maintain a manually edited balance and a separately calculated ledger balance without a defined reconciliation contract.

### 4.3 Debt payment

One operation coordinates the funding account, liability principal, transaction, debt-payment record and sometimes a calendar bill. The source validates linked records and amount splits before edits/deletes. These writes require a single database transaction or equivalent atomic server command.

### 4.4 Calendar settlement

Calendar bill payment links the scheduled item to one or more actual ledger transactions and derives paid/partial/overpaid/needs-review status. Deleting or undoing an imported transaction recomputes affected calendar settlement. The link graph and derived payment state must be updated atomically.

### 4.5 Statement import and matching

Importing a row may create a transaction, update account balance, create a debt-payment record and update the active batch. Matching can update a statement row, one or more transactions, a match group and transfer-side match metadata. Undo reverses all these effects.

**Cloud command boundary:** import one statement row, match/unmatch a group, undo a batch action. Each must preserve idempotency and be atomic.

### 4.6 Refunds and reversals

The transaction lifecycle validator prevents original expenses from being reduced below linked net refunds/reversals and blocks type changes while dependent reversals exist. Refunds share a finite refundable capacity with reversals. These constraints need server-side enforcement to prevent two devices from concurrently consuming the same remaining capacity.

### 4.7 Household settlement

Settlement records and credit events allocate an existing transfer/payment to household bills. They must not post a duplicate cash movement. Allocation totals are validated in cents against the transfer amount. Settlement, credit-event and mapping changes must be atomic and idempotent.

### 4.8 Savings/reserve movements

Sinking-fund and reserve movements change virtual allocations, while real bank cash movements are separate transactions/transfers. The cloud model must distinguish:
- actual account cash;
- virtual bucket/fund allocation;
- planned paycheque contribution;
- confirmed transfer into a reserve account;
- release/withdrawal from a virtual reserve.

These are related but not interchangeable amounts.

## 5. Backup validation coverage and gaps

### Current hard failures observed

- Top-level object must be a non-array object.
- Required arrays: `accounts`, `transactions`, `calendarBills`, `categories`.
- Selected optional arrays must be arrays when present.
- Account records must be objects with IDs; duplicate account IDs fail.
- Transaction records must be objects; duplicate transaction IDs fail; transaction amount must be numeric.
- Debt-payment records must be objects; duplicate debt-payment IDs fail.
- Calendar bill records must be objects.
- Category records must be objects with non-empty names.
- Some impossible self-links and malformed records are rejected.

### Current warnings rather than hard failures

- Missing transaction IDs.
- Transactions referencing missing accounts.
- Missing transfer destinations or self-transfer links.
- Transaction debt-account/debt-payment references that do not resolve.
- Missing or invalid refund/reversal relationships.
- Debt-payment records referring to missing/non-debt accounts or missing transactions.
- Schema-version mismatch.

### Material gaps for migration

1. No complete uniqueness validation for every collection (e.g. calendar bills, joint bills, savings funds, statement batches/groups, close events, household settlement IDs).
2. The validator does not prove every transaction/debt-payment pair is reciprocal and amount/split-consistent.
3. It does not fully validate calendar payment ownership, duplicate bill ownership, recurrence root/occurrence relationships or every stored payment ID.
4. It does not fully validate statement batch/group/row/transaction links.
5. It does not fully validate savings-fund legacy references and linked account consistency.
6. It does not validate all joint settlement, credit-event, adjustment and mapping references.
7. It warns on schema mismatch rather than building a versioned migration plan. The startup loader separately accepts only schema version 2, so import compatibility and startup compatibility are not the same contract.
8. It does not perform a full monetary invariant audit across stored account balances and all transaction postings.

**Recommendation:** Build a separate read-only migration validator that returns a structured report: hard blockers, warnings, orphan references, duplicate IDs by collection, reciprocal-link mismatches, monetary inconsistencies, unsupported versions and migration transformations. It must never modify the source backup.

## 6. Additional risks and design decisions

### R7 — Client-only validation is race-prone

Two browser sessions can both pass a local check, then write conflicting changes. Refund capacity, transfer updates, debt payment edits and settlement allocations need authoritative server-side validation plus concurrency control.

### R8 — Materialized account balances can drift

Transactions and account balances are both persisted. If a cloud write commits one without the other, balances become inconsistent. Select one source-of-truth strategy and define reconciliation.

### R9 — Legacy links are intentionally duplicated

Calendar payment relationships are stored on both bill and transaction. Debt payments are represented in both a transaction and a separate payment record. Statement matches are represented on rows, groups and transactions. These are compatibility and workflow choices, not redundant fields to casually delete.

### R10 — Monetary precision is mixed

Some calculations use integer cents (e.g. transfer legs, debt principal, statement allocation totals, household allocations); other stored fields are decimal dollar amounts. A cloud schema should use integer minor units for all persisted monetary amounts where possible, with explicit currency code and conversion at the UI boundary. Historical imported values must be normalized only with auditable before/after totals.

### R11 — The current transaction ID generator is not a global ID generator

It checks only the transactions collection. New cloud records need entity-specific or globally unique primary keys and an explicit mapping to legacy IDs.

### R12 — Backup export and recovery are separate from application sync

The local safety copy is a JSON snapshot of the entire current state stored under its own localStorage key. The backup destination file handle is stored in IndexedDB and is browser/device-specific. Neither should be treated as a cloud-sync record. Cloud migration must preserve a user-controlled export/restore route independently of the sync engine.

## 7. Recommended migration command boundaries

Do not expose generic client-side CRUD for all tables as the only business API. Preserve domain operations as explicit server commands, each with validation and transaction boundaries:

- `create_transaction` / `edit_transaction` / `delete_transaction`
- `create_internal_transfer` / `edit_internal_transfer` / `delete_internal_transfer`
- `record_debt_payment` / `edit_debt_payment` / `delete_debt_payment` / `record_debt_payment_reversal`
- `record_calendar_payment` / `unlink_calendar_payment` / `repair_calendar_payment_links`
- `import_statement_row` / `match_statement_group` / `unmatch_statement_group` / `undo_statement_batch_actions`
- `record_household_settlement` / `apply_settlement_credit` / `reverse_settlement_credit`
- `allocate_savings_fund` / `release_savings_fund` / `confirm_reserve_transfer`
- `close_month` / `reopen_month` / `close_year` / `reopen_year`

These are logical command names only, not implemented APIs.

## 8. Phase 2 acceptance and remaining work

This pass establishes the main relationships and high-risk command boundaries, but it does not yet constitute a fully exhaustive field dictionary. Remaining source work:

1. Enumerate the complete debt-account creation/edit schema and all account lifecycle paths.
2. Enumerate every field for statement rows, transfer matching, CSV/PDF parser outputs and import rules.
3. Complete joint settlement and credit-event record shapes, including reversal/void semantics and every mapping direction.
4. Complete savings fund history, allocation/release event shapes and all migration diagnostics.
5. Enumerate every recurring calendar occurrence generation and cancellation field.
6. Inspect close-history event schema and all monthly/year-end snapshot fields.
7. Generate a field-level inventory mechanically from every record creation/update path and compare it with this manual audit.
8. Define migration reconciliation reports, deterministic import idempotency keys, concurrency strategy, rollback and acceptance tests.

**No cloud database schema, provider, auth model, sync engine, offline behaviour or production migration is approved or implemented by this audit.**
