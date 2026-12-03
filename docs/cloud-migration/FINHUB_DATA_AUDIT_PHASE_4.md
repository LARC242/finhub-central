# FinHub Cloud Migration — Data Audit Phase 4

**Scope:** lifecycle and mutation-path audit of household settlement, statement import/reconciliation, recurring Calendar items, account lifecycle, savings/reserve ledgers, and month-end snapshots.  
**Source reviewed:** `index.html` on `cloud-migration/audit-foundation` (v430, 47,707 lines).  
**Status:** source audit only. No application code, production data, cloud schema, provider, authentication, or synchronization behavior was changed.

## 1. Household settlement and credit events

### What the available source establishes

The main HTML loads two external scripts from pinned jsDelivr commit URLs:

- `js/household-settlement-reconciliation.js` at commit `38a79ed2f35d332079ffabcef7e1d1738e5f25a7`
- `js/household-settlement-ui.js` at commit `10d8a99c4a0883c357368210339e19c9c7149842`

The referenced files could not be retrieved through the repository file endpoint at the audited branch or `main` (404). Therefore, the create/edit/reverse implementation in those modules remains an explicit audit gap; it must not be guessed from the HTML callers.

The HTML establishes these collections and links:

- `householdSettlements[]`, normalized to an array at startup.
- `householdSettlementCreditEvents[]`, also normalized to an array.
- A settlement references a bank transaction through `bankTransactionId`, a month through `ym`, and joint-bill allocations through `allocations[]`.
- Each allocation uses `settlementId`, `jointBillId`, and integer `amountCents`.
- Calendar items can carry `householdSettlementManaged` and `householdSettlementAllocations[]`; each calendar allocation stores `settlementId`, `jointBillId`, and `amountCents`.
- Active settlement filters generally exclude records with `reversedAt`, status `void`, or status `reversed`.
- Joint-month calculations subtract reversals from linked bank transactions and separately account for active settlement allocations and credit-event applications. The calculations cap the legacy transfer remainder to avoid counting reconciled allocations and applied credits twice.
- The household receivable used in net worth is calculated by the external `FinHubHouseholdSettlement.creditPositionCents(settlements, transactions, creditEvents)` API.

A fallback calendar linker in the HTML repairs a missing link only when a unique exact-date + normalized-name + personal-share-amount match is found. It avoids guessing when multiple candidates exist, writes a reciprocal calendar allocation, and resynchronizes the calendar paid state.

### Migration requirements / unresolved items

1. Retrieve and audit both exact pinned JavaScript modules before approving this domain.
2. Extract the full credit-event schema and event types, including application, reversal, void, and any credit creation/adjustment semantics.
3. Confirm whether a settlement's bank transaction must exist, whether it may be edited after allocation, and how reversal affects its bank transaction, allocations, credit balance, and calendar projections.
4. Enforce reciprocal-reference validation between settlement allocations, credit events, bank transactions, joint bills, and calendar allocations.
5. Treat the calendar allocation array and settlement ledger as linked projections unless module source proves which is authoritative. Do not migrate both as independent financial postings.
6. Preserve cents exactly. Never synthesize a second bank transaction for an already-posted household transfer.

**Gate:** household settlement migration is not schema-ready until the two external modules are available and the above write/reversal semantics are confirmed.

## 2. Statement import and reconciliation

### Batch envelope

`state.statementReconciliation` is initialized with `batches[]` and `groups[]`; it also uses a transient/current `activeBatch` object.

The active batch currently stores:

- `batchId` (generated as `stmt_batch_<timestamp>_<random>`)
- `accountId`
- `startDate`, `endDate`
- `rows[]`
- `statementEndDate`
- `statementOpeningBalance`, `statementClosingBalance`
- `updatedAt`

Archiving an active batch appends a compact batch-history record containing `batchId`, `accountId`, date range, `rowCount`, and `archivedAt`; the full rows are not copied into that archive summary. The active batch is then removed. This distinction matters: the archived batch metadata is not itself the full statement-row archive.

### Normalized statement row

The CSV and PDF paths create candidate rows with a shared core shape:

- `id` (timestamp/random row ID; `st_` for CSV, `pdf_` for PDF)
- `date`
- `bankDescription` and/or `description`
- `amount` (absolute positive amount)
- `signedAmount` (CSV and PDF parser paths preserve the signed bank movement)
- `type` (`Expense` or `Income`; explicit imported type can also identify `Debt` or `Transfer`)
- `accountId`
- `status` (initially `pending`)

CSV normalization can additionally supply explicit vendor, category, subcategory, debt account, payment type, principal, interest, transfer-to, and transfer-from fields through import defaults. It accepts either a single signed amount or separate debit/credit columns, rejects rows with both debit and credit populated, and skips invalid date/description/amount rows with parse diagnostics.

PDF parsing supports recognized RBC, EQ Bank, Scotiabank chequing, and Scotiabank Visa layouts. RBC direction is read from withdrawal/deposit columns and extraction is blocked when extracted totals do not agree with statement totals to the cent. Other supported PDF formats are explicitly presented for manual review; parser heuristics should not be treated as a bank-independent canonical format.

### Match graph and transaction metadata

- One-to-one matches use transaction-side statement match identifiers (including `statementMatchId`) and row-side matched status/linkage.
- Group matches create a `stmt_group_...` ID, mark each bank row `matched`, attach `matchedGroupId` and `matchedTransactionIds`, and create a group record containing `id`, `accountId`, `direction`, `bankRows[]`, `transactionIds[]`, `total`, `matchedAt`, and `active`.
- Non-transfer transactions may store `statementMatchGroupId`, `reconciledAt`, and `statementMatchDescription`.
- Internal transfer transactions use `transferStatementMatches[]`; each side record includes `accountId`, `rowId` or `groupId`, `date`, description, direction, and `reconciledAt`.
- Cross-account transfer matching can convert an existing expense/income transaction pair into one internal transfer without creating another transaction. It stores `transferOriginSnapshot`, `transferAddedSideAccountId`, `transferAddedSideRowId`, `transferAddedSideDirection`, and per-account match metadata.
- Statement links protect transactions from ordinary destructive type edits. An explicit unmatch/reversal path is required before reclassification.
- Group matching validates that bank and ledger totals agree exactly in integer cents, rejects fractional-cent inputs and unsafe integer totals, and requires the selected rows to belong to the same account and direction.
- Statement import prepares duplicate/match indexes before the financial mutation boundary, serializes a pre-processing state and pending-row snapshot, and restores both on an exception. The importer persists the review batch before final import decisions; row import is a separate action.
- Statement import row IDs and group/batch IDs are generated using timestamp/random fragments, not a central collision-proof ID registry.

### Migration requirements

1. Preserve the distinction between the full active batch rows, archived batch summaries, match groups, and transaction-side match metadata.
2. Validate every edge in both directions: row-to-transaction, group-to-row, group-to-transaction, and transfer-side account-to-row/group.
3. Preserve original bank descriptions, signed amounts, parser/import provenance, and raw source evidence where available. Do not normalize away the distinction between signed bank movement and positive transaction amount.
4. Treat the statement opening/closing balances and their date as evidence attached to a batch, not as transaction postings.
5. Keep import preview and commit as separate states. A cloud migration must not auto-import pending rows or silently change their match status.
6. Define idempotency for importing the same source statement more than once, including overlap ranges and duplicate-occurrence allocation.
7. Preserve undo/rollback semantics across the entire batch + transaction + account-balance + match graph, not only the batch rows.

## 3. Recurring Calendar occurrence lifecycle

The generator materializes occurrences from recurring roots over a rolling horizon: approximately 12 months backward and 24 months forward, extended to cover the currently viewed month plus 24 months. It supports weekly, biweekly, monthly, and yearly frequencies. Monthly/yearly dates clamp to the last valid day of the target month/year.

A root receives `recurrenceRootId` (normally its own ID) and `recurrenceAnchorDate`. Each generated occurrence:

- copies root metadata, then receives deterministic ID `<rootId>_rec_<YYYYMMDD>`
- stores `recurrenceRootId`, `recurrenceAnchorDate`, `recurrenceSlotDate`, and `recurrenceGenerated: true`
- starts unpaid and has its inherited `linkedTransactionId` removed
- receives future amount/vendor/description/principal defaults where present
- stores `amountMode`, `amountConfirmed`, and `amountNeedsReview`

The generator checks for an existing occurrence by root ID + slot date and honours `recurrenceSkipDates`. It stops at the exclusive `recurrenceEndDate` cutoff. A selected root/occurrence can be marked deleted using `recurrenceOccurrenceDeleted`; deleted occurrences are excluded from most calendar workflows. Generated occurrence edits preserve the root/slot identity and affect only that occurrence. A separate explicit “update future amounts” path updates future unpaid occurrences and stores future defaults on the root; paid or payment-linked occurrences are skipped.

### Migration requirements

- Enforce uniqueness on (recurrence root, recurrence slot date) across devices, not just a client-side pre-insert scan.
- Preserve root and generated records separately; do not flatten them into a single recurring schedule or regenerate historical paid occurrences.
- Preserve skipped slots, end cutoff, deleted-occurrence markers, amount mode/confirmation/review flags, per-occurrence overrides, and future-default fields.
- Generated occurrence IDs are deterministic from root + slot, which is a useful idempotency key, but root IDs themselves are not globally unique by construction.
- Keep payment/transaction links attached to the occurrence actually paid. Never copy paid state or linked transaction IDs from the root to a newly generated occurrence.

## 4. Account lifecycle

### Create and edit

The basic asset-account editor creates IDs using `Date.now().toString()`, stores name, type, individual type, balance, interest rate, and defaults `hidden: false`, `archived: false`. Editing this modal is limited to existing asset accounts and assigns those fields in place. Debt accounts have a separate editor and additional fields audited in Phase 3.

### Archive and restore

Archiving is allowed only when the account has zero balance and no future unpaid Calendar items linked to it. A local safety copy is required first. The account remains in `state.accounts`, receives `archived: true` and `archivedAt`, and its transaction, balance, and reconciliation history are retained. Restore clears the archive marker.

### Permanent deletion

Permanent deletion is a separate action restricted to archived accounts. It requires confirmation, exact account-name re-entry, and a local safety copy. It deletes transactions owned by the account, linked debt-payment records, Calendar references, and statement batches for that account. Transactions owned by other accounts are retained but have account cross-links and transfer-side match metadata removed. This is a destructive cascade and is not equivalent to archiving.

### Migration requirements

- Model account archival as a reversible lifecycle state; it must not cascade-delete history.
- Do not expose permanent deletion as a normal cloud migration or account-delete operation. It requires a separately designed retention/deletion workflow with dependency preview and explicit approval.
- Preserve account IDs and all transaction/debt/statement/calendar references. A migration must not silently detach cross-account transfer sides.
- Account ID generation by timestamp alone can collide across concurrent clients; use server-safe IDs for new cloud records while preserving existing IDs as legacy IDs.

## 5. Savings funds and variable reserve ledgers

The source contains multiple related but semantically distinct structures:

- `sinkingFundLedger`: versioned bucket collection. Bucket history includes opening/allocation/release/transfer-in/transfer-out activity; transfer pairs share a `transferId`. Allocation/release/transfer actions change virtual bucket balances and do not post bank transactions. Bucket allocation is constrained by real account unallocated cash.
- `savingsFundsLedger`: unified master funds collection plus migration metadata/diagnostics. Master funds preserve identity, classification, linked account, balance mode, target and legacy references. The migration logic explicitly uses stable legacy IDs and does not merge funds merely because names or balances look similar.
- `zbbTemplates[period].savings[]`: monthly/paycheque planner projections that can reference a unified fund or legacy bucket.
- `variableExpenseReserveLedger`: versioned virtual reserve ledger with `startPeriod` and `openingOverrides`; reserve position is calculated from opening override + scheduled paycheque allocations - actual eligible ledger spending. This is not a separate bank account.
- `zbbPoolTracking` and variable pool records: per-period/per-cycle working pool budget, bucket allocations, initialization flag, and a saved original plan with version, pool budget, and allocations.
- `variableBillReserveHistory` and `variableBillCashLedger`: separate variable-bill reserve/cash structures; their full event schemas still need a dedicated pass.

Sinking bucket allocation/release history entries can be edited in place by the current UI; transfers are paired records. Bucket deletion is permitted only at zero balance but can delete its history and linked planner/master-fund records after confirmation. This is a significant historical-retention decision to revisit for cloud.

### Migration requirements

- Keep real account balances, virtual sinking allocations, variable expense reserves, and planner allocations as separate accounting concepts.
- Preserve every event ID, date, type, amount, note, paired transfer ID, and linked account/fund/planner reference.
- Do not infer fund identity by display name; retain legacy identifiers and migration diagnostics.
- Prefer immutable compensating events for cloud corrections/deletions, while retaining the original legacy activity as imported history.
- Store money in integer minor units in the cloud representation, with a verified conversion from existing dollar decimals and cents fields.

## 6. Monthly close snapshot lifecycle

Monthly close is versioned and append-only through `closeHistory[]`; `monthlyCloseSnapshots[period]` and `yearEndSnapshots[year]` remain compatibility/current projections. Each close-history event includes `id`, per-period `sequence`, `periodType`, `periodKey`, `eventType`, `occurredAt`, `reason`, `previousEventId`, and an exact cloned `snapshot`. Legacy close projections are migrated into closed/reopened events once, using a `legacyKey` to prevent duplicate migration.

A monthly snapshot includes:

- `period`, `periodEndDate`, `closedAt`, `revision`, `status`
- `balanceExceptions[]`
- `income`, `expenses`, `transactionCount`, `unmatched`
- `checklist`, `outstandingItems[]`
- `accountBalances[]` with account ID/name/type, as-of balance, balance basis, activity counts, and statement balance
- `budgetPlanSnapshot` and `budgetActualSnapshot`
- `lastCloseEventId`

The budget plan snapshot deep-copies the exact period template, paycheque tracking, pool tracking, variable pool categories, and a paycheque plan breakdown. The breakdown is explicitly planned-only; actual transaction activity remains monthly and is not artificially attributed to paycheques. The budget actual snapshot stores reconciliation rows/findings and a summary. If the required budget data is unavailable, the snapshot records that status rather than reconstructing figures later.

Reopening creates a separate history event with a required reason and leaves the old snapshot preserved. Reclosing after reopening creates a new revision/event linked to the previous event.

### Migration requirements

- Treat `closeHistory` as the historical audit log and preserve exact snapshot JSON, ordering, sequence, reason, and previous-event links.
- Preserve compatibility projections without using them to overwrite event history.
- Do not recalculate or reconstruct historical account balances, budget plans, or actuals from current transactions/templates.
- Preserve unavailable/incomplete status and exception details as originally recorded.
- Validate event chain continuity, unique IDs, per-period sequence uniqueness, and projection-to-latest-event consistency.

## 7. Mechanical persistence inventory (index.html)

A source-level regex scan found writes/replacements to approximately **95 distinct top-level `state.*` properties** in the HTML. This is an inventory aid, not a complete semantic write-set: dynamic property names, nested mutations, external scripts, and indirect helper calls can be missed.

Direct browser persistence calls observed include:

- Primary serialized state: `localStorage.setItem(FINHUB_STATE_KEY, JSON.stringify(state))` in `saveData()`.
- Backup reminder snooze key.
- Local safety-copy key.
- Sidebar expansion and section-order keys.
- Disclosure preferences.
- Joint-notes height.
- Sidebar net-worth preference.
- Account transaction column widths.
- IndexedDB database for backup file-handle metadata.

The app therefore has both a canonical serialized state payload and independent presentation/device-local persistence. These must be classified separately in cloud design; not every UI preference belongs in shared financial state.

## 8. Phase 4 migration-readiness findings

| Area | Readiness | Main reason |
|---|---|---|
| Statement batches and match graph | Partial | HTML paths and graph structures inspected; full row import mutation/undo coverage still needs a dedicated pass |
| Recurring Calendar | Stronger, not approved | Root/slot idempotency and lifecycle are visible; cross-client uniqueness and all delete/edit paths still need validation |
| Account archive/restore | Stronger, not approved | Reversible archive semantics and retention dependencies are visible |
| Permanent account deletion | Blocked | Destructive cascade requires a cloud-specific retention/deletion policy |
| Savings/reserves | Partial | Multiple distinct ledgers are visible; variable-bill event schemas and all mutation paths remain to inspect |
| Monthly close history | Stronger, not approved | Snapshot and event shapes are visible; full year-end nested snapshot schema still needs inspection |
| Household settlement/credits | Blocked | Core create/edit/reverse logic resides in two externally loaded JS files that could not be retrieved |

## 9. Next audit work before design approval

1. Obtain the two exact household-settlement module sources and complete the settlement/credit create-edit-reverse audit.
2. Complete statement row import/unmatch/delete/reversal flows and map every transaction/account-balance side effect.
3. Audit all variable-bill reserve and variable-bill cash-ledger event writers.
4. Inspect the complete unified savings-fund mutation paths and all linked planner projections.
5. Complete year-end snapshot nested schema and event lifecycle.
6. Build a formal data dictionary with required/optional fields, types, units, IDs, owner/authority, lifecycle, and reference targets.
7. Run a static reference/uniqueness scan across all persisted collections and prepare a read-only validation report format.

**No cloud implementation should begin from this phase alone.** The household settlement domain and remaining mutation paths are still incomplete, and the destructive account deletion semantics require an explicit product decision.
