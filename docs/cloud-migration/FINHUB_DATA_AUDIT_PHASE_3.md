# FinHub Cloud Migration — Lifecycle, History & Remaining Schema Audit (Phase 3)

**Audit date:** 2026-12-02  
**Repository:** `LARC242/finhub-central`  
**Audited ref:** `cloud-migration/audit-foundation`  
**Source:** `index.html`, v430, blob `54ca70a25aa93e3afb61c861232be9cab46f8ef0`  
**Scope:** Follow-up inspection of debt-account details, recurring calendar lifecycle, savings activity, close-history snapshots, household-settlement reconciliation and data-health behaviour. Static source review only; no live financial records or browser storage accessed. No application code changed.

## 1. Executive findings

This pass fills several gaps left open in Phases 1 and 2:

- Debt accounts have their own extended metadata and APR history; they are not just asset accounts with a different type.
- Recurring Calendar records preserve a root, generated occurrences, skipped dates, an end date and occurrence-specific deletion state. This lifecycle must be represented explicitly in cloud data.
- Sinking-fund activity history is an independent virtual allocation ledger. Allocation, release and bucket-to-bucket transfer entries change virtual bucket balances, not bank account balances.
- Monthly/year-end close history is explicitly designed as an append-only event ledger. The current period maps are compatibility projections, not the authoritative audit trail.
- Household settlement reconciliation is layered over existing bank transactions and scheduled bills. The source includes a read-only reconciliation path that flags mismatches instead of suppressing ledger activity.
- Data Health and backup validation provide some existing integrity checks, but they do not yet amount to a complete cloud migration validator.

## 2. Debt account data dictionary

Debt accounts are stored in `state.accounts[]` with `type === 'debt'`, but use a separate editor from asset accounts.

Observed debt-specific fields:

| Field | Meaning / behaviour |
|---|---|
| `startBal` | Starting balance used as a historical baseline; defaults to current balance when absent |
| `apr` | Current APR |
| `aprHistory[]` | Effective-dated APR history |
| `minPay` | Minimum payment amount |
| `aprAfterChange` | Future/promotional APR |
| `aprChangeDate` | Effective date for future APR |
| `dueDay` | Day of month for due date |
| `dueWeekendRule` | Weekend adjustment rule |
| `paymentMethod` | Principal/interest behaviour; observed values include custom and interest-only |
| `limit` | Credit limit |
| `notes` | User-entered debt notes |

APR history entries observed:
- `effectiveDate`
- `apr`
- `recordedAt`
- `source`

When the current APR changes, the source appends or replaces an entry for the effective date, keeps entries sorted by effective date, and preserves a baseline entry when the earlier rate is known. A future APR is stored separately from the current rate until its effective date.

**Migration implications:**
- Preserve the APR timeline; do not flatten to the current APR.
- Preserve whether the starting balance is known or inferred.
- Keep the due-day/weekend rule and payment method because they affect projections and principal/interest defaults.
- Distinguish a debt account's current balance from its opening/start balance and from close snapshot balances.
- Do not infer the sign convention from account type alone: the posting helper explicitly supports liabilities represented as either positive or negative balances.

## 3. Recurring Calendar lifecycle

Observed recurrence fields across root and generated records:
- `recurring`
- `recurrenceRootId`
- `recurrenceAnchorDate`
- `recurrenceGenerated`
- `recurrenceSlotDate`
- `recurrenceSkipDates[]` on the root
- `recurrenceEndDate` on the root
- `recurrenceOccurrenceDeleted` on the root
- `recurrenceOccurrenceDeleted` may also be read on an occurrence during filtering
- `amountMode` and `amountConfirmed` influence fixed/variable scheduled amounts

Observed lifecycle behaviour:
1. Creating a recurring root assigns its own ID as `recurrenceRootId`, stores its anchor date, and marks it as not generated.
2. Generated occurrences refer back to the root and preserve a slot date. Editing one generated occurrence retains its root and slot identity and does not rewrite the series.
3. Deleting one occurrence adds its date to the root's `recurrenceSkipDates[]`; the rest of the series remains.
4. Ending a series from a selected date stores `recurrenceEndDate` and removes future generated unpaid occurrences, while preserving earlier or paid occurrences and the root as series metadata.
5. A root occurrence can be hidden/marked deleted without deleting the root record itself.
6. A schedule with payment history cannot simply be deleted. Partial and full payment history must first be reversed or removed through the payment workflow.
7. Updating future amounts is selective; occurrences with payment/receipt history are left unchanged.

**Migration implications:**
- Treat the root as a series definition and generated occurrences as distinct scheduled instances.
- Preserve each occurrence ID, slot date, payment links, and payment status.
- Preserve skip dates and end date as series lifecycle events or explicit fields.
- Do not regenerate historical occurrences on import. Import should preserve the exact existing generated set.
- Recurrence generation must be deterministic and idempotent across devices; two clients must not create duplicate occurrences for the same root/slot.
- A cloud-side recurrence worker must use a uniqueness constraint on (root ID, recurrence slot) or equivalent.

## 4. Sinking-fund activity history

The legacy sinking-fund bucket has a balance and a `history[]` list. The activity editor creates entries with:
- `id` (from `sinkingBucketId()`, timestamp plus random suffix)
- `date`
- `type`
- `amount`
- `note`
- optional transfer metadata: `transferId`, `otherBucketName`

Observed activity types:
- `allocation`
- `release`
- `transfer-out`
- `transfer-in`

Behaviour:
- Allocation increases a bucket's virtual balance and is limited by unallocated cash in the linked real asset account.
- Release decreases the bucket's virtual balance and returns money to the account's unallocated pool.
- Transfer moves an allocation between two buckets linked to the same real asset account; it writes paired transfer-out/transfer-in entries with the same `transferId`.
- Editing an allocation/release updates the historical entry and adjusts the bucket balance by the difference; it rejects changes that would make the bucket negative or allocate more than unallocated cash.
- Deleting a bucket is restricted when it still has a balance; bucket history can be deleted when the bucket is empty, so that destructive operation needs explicit confirmation and audit protection.

**Migration implications:**
- Preserve activity IDs and paired transfer IDs.
- Preserve event order/date and notes.
- Do not treat these entries as bank transactions.
- If the cloud design moves to an immutable activity ledger, model corrections as compensating entries rather than silently editing historical events. This is a recommended cloud design improvement, not current application behaviour.
- Reconcile bucket balances against activity history before migration; report any opening balance or legacy adjustments not represented by activity entries.

## 5. Unified savings-fund migration findings

The existing migration creates deterministic fund IDs:
- `fund_<bucketId>` for bucket-backed funds.
- `fund_planner_<plannerItemId>` for planner-only funds.

Observed unified fund fields:
- `id`
- `legacyBucketId`
- `legacyPlannerItemIds[]`
- `name`
- `classification`
- `linkedAccountId`
- `balanceMode`
- `balanceCents`
- `targetCents`
- `targetDate`
- `monthlyCents`
- `splitMode`
- `split[]`
- `history[]`
- `status`
- `createdAt`, `modifiedAt`
- `legacyRefs`

Important distinction:
- Bucket-backed funds use a shared balance and copy bucket balance/history into the unified fund.
- Planner-only items linked to a real account use `balanceMode: 'dedicated'` and `balanceCents: null`; their balance is read from the actual account, not duplicated.
- Planner-only items without a linked account use a shared stored balance based on the planner's start/saved balance values.
- Similar names are explicitly not sufficient to merge records. Only explicit IDs/links are used to associate planner items and buckets.
- Migration diagnostics are collected and stored in the savings ledger migration object.

**Migration implications:** Treat `balanceMode` as a semantic rule, not a display flag. A dedicated fund must not create a second balance that competes with the linked bank account.

## 6. Household settlement reconciliation

The source's budget-to-ledger reconciliation reads active `householdSettlements[]` for a period. The observed settlement fields include:
- `id`
- `ym`
- `bankTransactionId`
- `allocations[]`
- `status`
- `reversedAt`

Allocation fields observed:
- `settlementId`
- `jointBillId`
- `amountCents`

The reconciliation process:
1. Finds the bank transaction through `bankTransactionId`.
2. Totals allocation `amountCents`.
3. Compares the total to the absolute transaction amount in cents.
4. If the transaction is an Expense and the totals agree within five cents, it excludes the aggregate transaction from category/unbudgeted matching so allocations can be reconciled to individual scheduled bills.
5. If the bank transaction is missing, or the amount/type does not agree, it raises a warning and leaves the bank transaction in ordinary ledger matching.

Household-managed Calendar bills also contain `householdSettlementAllocations[]`; each allocation references a settlement and joint bill. Active settlement IDs are used to calculate paid amounts. Reversed/void settlements are excluded.

Credit-event records are referenced through:
- `settlementId`
- `jointBillId`
- `type` (including `application`)
- `amountCents`
- `reversedAt`
- `status`

**Important scope note:** This pass inspected the reconciliation/read paths and the record fields they consume. It did not yet capture every write path and complete schema for creating, reversing and applying household settlement credit events. That remains a Phase 4 task.

## 7. Close-history event schema

The source explicitly describes `closeHistory` as the append-only event ledger. The monthly and yearly snapshot maps remain compatibility projections used by existing screens/reports.

Observed close-history event fields:
- `id`
- `sequence`
- `periodType` (`monthly` or `yearly`)
- `periodKey`
- `eventType` (`closed` or `reopened`)
- `occurredAt`
- `reason`
- `previousEventId`
- `snapshot` (deep-cloned snapshot at event time)
- optional `legacyKey`

Event ID generation uses `crypto.randomUUID()` when available, otherwise a timestamp plus random suffix.

Legacy migration:
- Existing monthly and yearly snapshots are copied into close-history events.
- A legacy reopened snapshot may produce a closed event plus a reopened event.
- `closeHistoryInitialized` prevents the migration from repeating.
- The legacy nested `priorSnapshot` is removed after it is copied into the separate historical event.
- The current snapshot map is updated with `lastCloseEventId`.

Monthly close snapshot fields observed:
- `period`, `periodEndDate`, `closedAt`, `revision`, `status`
- `balanceExceptions[]`
- `income`, `expenses`, `transactionCount`, `unmatched`
- `checklist{}`
- `outstandingItems[]`
- `accountBalances[]`
- `budgetPlanSnapshot`
- `budgetActualSnapshot`
- `lastCloseEventId` (projection pointer)

Account-balance snapshot entries:
- `id`, `name`, `type`, `balance`, `asOfDate`
- `balanceBasis`, `activityCount`, `undatedActivityCount`
- `statementBalance`

Year-end snapshot fields observed:
- `year`, `periodEndDate`, `closedAt`, `revision`, `status`
- `balanceExceptions[]`, `checklist{}`
- `income`, `expenses`, `transactionCount`, `unmatched`
- `monthlyCloseCoverage`, `accountBalances[]`, `outstandingItems[]`
- `lastCloseEventId`

The monthly budget plan snapshot includes a captured template and planned paycheque-cycle breakdowns. The actual snapshot preserves the output of the Budget-to-Ledger Reconciliation at close time. It explicitly does not reconstruct historical actuals from the current ledger if the snapshot was unavailable when the month was closed.

**Migration implications:**
- Migrate close events in sequence and preserve `previousEventId`, reason and the exact embedded snapshot.
- Treat `closeHistory` as authoritative and current snapshot maps as compatibility/read projections.
- Do not recompute historical close snapshots from current transactions or current budgets.
- Use a server-generated immutable event ID and server-side sequence/locking per period to avoid concurrent duplicate sequence numbers.
- Keep closed and reopened events as separate records; do not overwrite the original closed event.

## 8. Import and data-health observations

### 8.1 Statement import

The active statement batch persists in `statementReconciliation.activeBatch`. Statement rows move through statuses such as pending, duplicate, matched, imported and skipped. Importing a row:
- validates the row;
- may request explicit linkage for debt-payment reversals;
- creates a transaction with a statement-import ID;
- for a debt payment, creates a linked debtPayments record and posts principal to the liability;
- may match the imported transaction to a Calendar bill;
- persists the updated active batch and rerenders the relevant financial views.

The PDF/CSV parsing and row-normalization implementation is extensive and asynchronous. A full parser output dictionary is not complete in this phase.

### 8.2 Data Health

The Data Health screen checks transaction/account relationships, duplicate or missing IDs, reconciliation state and related financial exceptions. It is a useful operational review surface, but it is not the same as a migration gate:
- Some checks are warnings rather than blockers.
- It does not cover every collection and every reciprocal relationship.
- It is designed for user-facing review, not a complete pre-import audit report.

### 8.3 Backup and restore

- JSON backup exports the complete current `state` object.
- Excel export includes a full-state JSON restore sheet plus selected human-readable sheets.
- Excel restore reads the JSON restore sheet, then replaces selected collections with the corresponding workbook sheets when present.
- Import has a 50 MB file-size limit.
- Restore validates a parsed backup, creates a local safety copy, captures undo, replaces `state`, initializes defaults/migrations and saves.
- The local safety copy stores a deep clone of the entire current state in a separate localStorage key.
- The backup file handle is stored in IndexedDB and is browser/device-specific.

**Risk:** Excel's human-readable sheets can override selected collections from the embedded full-state JSON. A migration/export design must be explicit about which representation is authoritative and must not silently merge partial workbook sheets into a cloud dataset.

## 9. Data integrity and migration gate — proposed

Before any cloud import is allowed, produce a read-only validation report with the following sections:

1. **Source identity:** backup file hash, schema version, export timestamp if present, file size, import run ID.
2. **Collection counts:** count every supported collection, including optional and nested collections.
3. **Primary-key checks:** missing/duplicate IDs per entity type.
4. **Reference checks:** missing account, transaction, calendar root, debt payment, statement batch/group/row, joint bill, settlement, fund and close-event references.
5. **Reciprocal-link checks:** transaction ↔ debt payment, transaction ↔ Calendar bill, statement row ↔ group ↔ transaction, fund ↔ legacy bucket/planner item.
6. **Lifecycle checks:** recurring root/occurrence consistency, skipped dates, payment-history protection, close-event sequence and previous-event chain.
7. **Monetary checks:** integer-cent conversion, payment split totals, transfer source/destination effects, debt principal postings, household allocation totals, bucket history-to-balance reconciliation.
8. **Historical checks:** close snapshot totals and links preserved as captured, no automatic reconstruction.
9. **Transformation preview:** exact before/after counts and totals for every normalization or schema upgrade.
10. **Rollback package:** untouched source backup, migration mapping table, write journal and reversible import batch.

No validation step should write to the source file or live cloud records.

## 10. Phase 4 work remaining

The following items still require targeted source inspection before a final schema can be approved:

1. Complete household settlement and credit-event create/edit/reverse flows.
2. Full statement row schema, CSV/PDF normalization fields, import-rule schema and transfer-side match lifecycle.
3. Full savings fund activity/history event schema and variable reserve allocation/release event schema.
4. All account create/edit/archive/delete paths, including debt account creation and deletion.
5. Full recurring occurrence generator, recurrence cadence semantics and idempotency behaviour.
6. Full close snapshot nested schema, including every budget-plan and budget-actual snapshot field.
7. Every collection's primary-key uniqueness and all reference directions.
8. A mechanical inventory of all state property writes, direct localStorage keys and all saveData call sites.
9. A proposed data dictionary with required/optional fields, types, units, defaults, lifecycle and ownership for each entity.

**No cloud provider, schema, identity model, sync engine, offline mode or production migration has been selected or implemented.**
