# FinHub Cloud Migration — Detailed Data Audit (Phase 1)

**Audit date:** 2026-12-02  
**Repository:** `LARC242/finhub-central`  
**Audited ref:** `cloud-migration/audit-foundation`  
**Source:** `index.html`, v430, blob `54ca70a25aa93e3afb61c861232be9cab46f8ef0`  
**Scope:** Static source inspection only. No browser storage, live financial records, backups, or production data were accessed. No application code was changed.

## 1. Executive findings

1. The operational application state is one serialized JavaScript object named `state`, persisted as JSON in localStorage.
2. The current key is `finhub_stage1_test_v1__state`; the prefix is `finhub_stage1_test_v1__`. The declared schema version is **2**.
3. `saveData()` at approximately line 8364 is the central persistence writer. It updates `state.schemaVersion`, serializes the complete state, and writes it to the primary localStorage key.
4. Startup performs numerous additive/defaulting migrations directly against `state` and calls `saveData()` around line 8355. Startup is therefore a write path, not a read-only initialization.
5. The primary state is not the only browser-persisted information. The source also writes independent UI preferences and stores a File System Access handle in IndexedDB for backup-file convenience. These must be inventoried separately from financial records.
6. There is a material legacy-safety issue to resolve before any migration implementation: if the primary key contains JSON whose `schemaVersion` is not exactly 2, startup rejects it as loadable state, falls back to a blank default object, and later calls `saveData()` against the same key. This can overwrite an incompatible/older payload. A future cloud migration must first introduce a non-destructive load/upgrade gate and preserve the original raw payload.
7. The model is relational in practice despite being stored as one document. Many records refer to other records by IDs, and several workflows require coordinated updates across multiple collections.

## 2. Persistence inventory

### 2.1 Primary operational state

| Property | Verified source behaviour |
|---|---|
| Storage engine | `window.localStorage` |
| Namespace prefix | `finhub_stage1_test_v1__` |
| State key | `finhub_stage1_test_v1__state` |
| Serialization | `JSON.stringify(state)` |
| Deserialization | `JSON.parse(localStorage.getItem(FINHUB_STATE_KEY))` |
| Schema constant | `FINHUB_SCHEMA_VERSION = 2` |
| Load acceptance | Parsed object is accepted only when `parsed.schemaVersion === 2` |
| Central writer | `saveData()`, approx. line 8364 |
| Startup write | Additive initialization/migrations followed by `saveData()`, approx. line 8355 |

The application currently replaces the entire serialized state value on each save. There is no field-level durable write boundary in the current implementation.

### 2.2 Other browser persistence

| Key / database | Purpose | Classification |
|---|---|---|
| `finhub_stage1_test_v1__backup_reminder_snooze_until` | Backup reminder snooze timestamp | UI preference |
| `finhub_stage1_test_v1__safety_copy_v1` | Local safety copy containing a cloned `state`, reason and timestamp | Recovery artifact; contains financial data |
| `finhub_stage1_test_v1__sidebar_expanded` | Sidebar expanded/collapsed preference | UI preference |
| `finhub_stage1_test_v1__joint_notes_height` | Joint notes panel height | UI preference |
| `finhub_stage1_test_backup_handles_v1` / object store `handles` | IndexedDB persistence for latest JSON backup file handle | Browser capability metadata; not the operational data store |
| `finhub_stage1_test_v1__*` keys for section ordering, disclosure state, sidebar net-worth display and other controls | Independent UI preferences | UI preference; exact constants and all call sites still require a complete preference inventory |

Additional standalone `STORAGE_KEY` localStorage use exists for Account Transactions column widths, and generic key-based localStorage use exists for collapsible-section state. The exact constants and all preference keys must be captured in the next pass. These preferences should not be mixed into the financial-record schema without a product decision.

## 3. Primary state catalogue

The following is the union of the fresh-install default object and top-level properties subsequently initialized or accessed in the inspected source. Presence in the union does not mean every property exists in every historical saved state; many are optional and are defaulted during startup.

### 3.1 Core financial collections

- `accounts` — asset and debt account records.
- `transactions` — canonical transaction ledger; includes expenses, income, transfers, debt payments, interest charges and reversal-related metadata.
- `calendarBills` — scheduled income, expense and debt items; recurring roots and generated occurrences are represented here.
- `debtPayments` — structured debt-payment records linked to ledger transactions and both debt/funding accounts.
- `jointBills` — household/shared bill records.
- `jointMetaData` — month-keyed household metadata.
- `jointAdjustments` — adjustment records linked to joint bills/months.
- `jointExpenseMappings` — mapping between household allocation records and ledger transactions.
- `netWorthSnapshots` — dated net-worth snapshots.

### 3.2 Budget and planning

- `zbbTemplates` — month-keyed templates with groups `incomes`, `bills`, `variable`, `debts`, `savings`; later code also uses `variableBills`.
- `zbbTracking` — nested period/item tracking values.
- `zbbPoolTracking` — nested period/paycheque-cycle variable-pool tracking.
- `variablePoolCategories` — categories included in the variable pool.
- `budgetUnbudgetedDecisions` — keyed decisions about unbudgeted findings.
- `extraDebtAllocationsByPaycheque`, `extraPayoff`, `extraPayoffPerPaycheque`, `extraPayoffThirdPay`, `debtStrategy` — debt-planning preferences and allocations.
- `selectedPayCycle`, `selectedZbbPeriod`, `selectedJointYM` — current planner selections.

### 3.3 Savings and reserves

- `sinkingFundLedger` — legacy bucket ledger, shaped as `{version, migrationVersion, buckets[]}`.
- `savingsFundsLedger` — unified fund ledger, shaped as `{version, funds[], migration{version, completedAt, diagnostics[]}}`.
- `variableExpenseReserveLedger` — virtual reserve configuration, initially `{version, startPeriod, openingOverrides{}}`.
- `variableBillCashLedger` — virtual cash-reserve ledger, initially `{version, items{}}`; each item entry is keyed by a variable-bill item ID and includes accountId, openingBalance, allocations[], releases[], startDate.
- `variableBillReserveHistory` — item/period history.
- `archivedVariableBuckets` — archived variable-budget items.
- `variableBillsPoolCleanupVersion`, `variableBillsPoolSuppressed` — migration/cleanup flags.
- `savingsFundingClassificationEvents`, `savingsFundingClassificationVersion`, `savingsFundsMigrationReport` — savings classification migration metadata.
- `savingsAllocationExpanded` — planner UI state.

### 3.4 Statement import and reconciliation

- `statementReconciliation` — object containing `batches[]`, optional `activeBatch`, and `groups[]`.
- `statementCsvMappings` — saved CSV column mappings.
- `importRules` — statement-import categorization rules.
- `vendorCleanupRules`, `merchantRules`, `incomeVendorRules` — vendor normalization and categorization rules.
- `savedCounterparties` — directories for `vendors[]`, `payers[]`, and `creditors[]`.

### 3.5 Categories and transaction taxonomy

- `categories` — expense buckets with subcategories.
- `debtCategories` — debt-specific buckets with subcategories.
- `incomeCategories` — income buckets.
- `transactionTypes` — standard types plus supported custom types.
- `transactionTaxonomyVersion` — taxonomy migration version.

### 3.6 Integrity, close and historical reporting

- `integrityExceptionRegister` — current exception records.
- `integrityExceptionEvents` — append-style exception lifecycle events.
- `closeHistory` — historical monthly/yearly close events.
- `closeHistoryInitialized` — close-history migration marker.
- `monthlyCloseChecklist`, `monthlyCloseSnapshots` — month-keyed checklist and close snapshots.
- `yearEndChecklist`, `yearEndSnapshots` — year-keyed checklist and close snapshots.
- `lastBackupAt` — last JSON export initiation timestamp.

### 3.7 Application settings and UI state

- `schemaVersion`, `darkMode`, `privacyBlur`, `appThemeColor`, `appVisualTheme`, `appCustomTheme`, `appAccentHex`, `appBackgroundHex`, `appBackgroundImageUrl`, `appSectionBackgrounds`.
- `currentYear`, `currentMonth`, `calendarView`, `ledgerView`, `ledgerViewDensity`, `ledgerSortOrder`, `ledgerColumnPrefs`, `ledgerListPrefs`.
- `dashboardPeriod`, `dashboardOrder`, `dashboardLayout`, `dashboardCustomRange`, `dashboardSelectedMonth`, `dashboardBudgetCollapsed`, `spendingChartLevel`, `transactionAnalyticsLevel`, `collapsibles`.
- `accountOrder`, `showHiddenAccounts`, `availableToSpendAccountIds`, `availableToSpendReserved`.
- `lastUsedAccountId`, `lastUsedCategory`, `lastUsedIncomeCategory`, `lastUsedIncomeSubcategory`, `lastUsedDebtTargetId`, `lastUsedTransferToAccountId`.
- `extraPayoff` and `debtStrategy` are listed above because they also affect planning calculations.

## 4. Record shapes and relationship map

The shapes below are source-derived examples, not a claim that every legacy record has every field. Optional fields, legacy aliases and workflow-specific extensions exist.

### 4.1 Accounts

The asset-account editor creates records with:
- `id` (currently generated from `Date.now().toString()`)
- `name`
- `type` (asset/debt classification)
- `individualType`
- `balance`
- `interestRate`
- `hidden`
- `archived`

Other account fields are used elsewhere (including debt payment method/classification, statement balance and reconciliation data); full account-field enumeration remains open. Do not assume the asset editor's field list is the complete account schema.

### 4.2 Transactions

Manual transaction creation includes:
- `id` (generated through `generateUniqueTransactionId('tx')`)
- `date`, `desc`, `vendor`, `type`, `category`, `subcategory`
- `amount`, `accountId`, `source`

Conditional/workflow fields include refund links (`refundOfTransactionId`, `refundKind`, `refundOriginalCategory`), debt links (`debtAccountId`, `debtPaymentId`, `debtPrincipalAmount`, `debtInterestAmount`, `debtBalanceSignBefore`, `paymentType`), scheduled-item links (`calendarBillId`, `scheduledMatchStatus`), transfer destination (`transferToAccountId`), statement match metadata and reversal links. Split/import workflows can add further fields; this list is not exhaustive.

### 4.3 Calendar bills

The scheduled-item editor creates/updates:
- `id`, `date`, `desc`, `vendor`, `category`, `subcategory`, `type`, `amount`
- `amountMode`, `amountConfirmed`, `accountId`, `recurring`, `paid`
- For debt items: `debtAccountId`, `principalAmount`
- For recurring items: `recurrenceRootId`, `recurrenceAnchorDate`, `recurrenceGenerated`; generated occurrences can include `recurrenceSlotDate`.
- Payment linkage fields are maintained by the calendar payment workflow, including `paymentTransactionIds` and/or `linkedTransactionId`.

A recurring series and its generated occurrences must not be flattened into one record without preserving root/occurrence identity and payment history.

### 4.4 Debt payments

The dedicated debt-payment workflow stores:
- `id`, `accountId` (debt account), `fundingAccountId` (asset account), `transactionId`
- `date`, `desc`, `amount`, `principalAmount`, `interestAmount`, `paymentType`
- `fundedFromPreviouslyBudgetedSavings`, `source`, `debtBalanceSignBefore`

The linked transaction stores the same payment ID in `debtPaymentId`, the debt account in `debtAccountId`, and the split in `debtPrincipalAmount` / `debtInterestAmount`. Deletion validates that the links, amounts and account relationships agree before reversing balances.

### 4.5 Reconciliation

- `statementReconciliation.activeBatch` stores the current import/reconciliation work-in-progress: `batchId`, `accountId`, date range, raw/normalized `rows[]`, statement end date, opening/closing balances and `updatedAt`.
- Archived `batches[]` retain batch ID, account ID, date range, row count and archive timestamp.
- `groups[]` represent grouped matches with `id`, `accountId`, `direction`, `bankRows[]`, `transactionIds[]`, `total`, `matchedAt`, `active`.
- Bank rows can point back through `matchedTransactionId`, `matchedGroupId`, or `matchedTransactionIds`. Transactions can hold statement match group metadata; transfers have a separate `transferStatementMatches[]` structure.

Reconciliation is not merely a status flag. It is a graph of statement rows, batches, account IDs, ledger transaction IDs and grouped matches.

### 4.6 Budget and savings records

- `zbbTemplates` is keyed by month (YYYY-MM); each template contains named arrays for budget groups. Planner items have IDs and may be linked across periods.
- `zbbTracking` is nested by period then item ID; values are per-item tracking objects.
- `zbbPoolTracking` is nested by period then paycheque cycle; values are pool tracking records.
- Sinking-fund bucket IDs use an `sfb_` prefix plus timestamp/random suffix. Buckets link to an asset account and may link to planner item IDs.
- Unified savings funds use stable application-level IDs such as `fund_<bucketId>` or `fund_planner_<plannerItemId>`; they retain legacy bucket/planner references, linked account, balance/target/monthly values in cents, split settings, history and status.
- Variable bill cash records are keyed by planner item ID; each entry has `accountId`, `openingBalance`, `allocations[]`, `releases[]`, and `startDate`.

The savings migration explicitly avoids merging planner goals solely because their names are similar. This is a key integrity rule to preserve.

### 4.7 Household bills and allocations

- Joint bill records are month-specific and carry IDs.
- Joint adjustments carry `id`, `ym`, `billId`, `billName`, type and amount fields.
- Joint e-Transfer allocations carry their own ID, `jointBillId`, `jointBillName`, category, subcategory and `amountCents`.
- `jointExpenseMappings` associates household allocation detail with a transaction; the settlement workflow intentionally avoids creating duplicate bank transactions.

### 4.8 Integrity and close records

- Exception register entries have IDs, fingerprint, period, level, kind, description, affected transaction IDs/count, status and lifecycle timestamps.
- Exception events have IDs, `exceptionId`, fingerprint, period, action, reason and timestamp.
- Monthly/year-end snapshots are keyed by period/year. They preserve point-in-time account balances, checklist state, reporting totals and captured budget/reconciliation information.
- `closeHistory` records versioned closed/reopened events with period type/key, sequence, event type, snapshot, reason and previous-event linkage.

## 5. ID and relationship findings

| Parent / record | Reference field | Target |
|---|---|---|
| Transaction | `accountId` | Account used for cash movement |
| Transfer transaction | `transferToAccountId` | Destination asset account |
| Transaction | `debtAccountId` | Liability account |
| Transaction | `debtPaymentId` | Debt-payment record |
| Transaction | `calendarBillId` | Scheduled calendar bill |
| Refund transaction | `refundOfTransactionId` | Original transaction |
| Reversal transaction | `reversalOfTransactionId` | Original transaction |
| Debt payment | `accountId` | Debt account |
| Debt payment | `fundingAccountId` | Asset account |
| Debt payment | `transactionId` | Ledger transaction |
| Calendar bill | `accountId` / `debtAccountId` | Funding / liability accounts |
| Calendar occurrence | `recurrenceRootId` | Recurring root bill |
| Calendar bill | `paymentTransactionIds` / `linkedTransactionId` | Ledger transaction(s) |
| Reconciliation batch/group | `accountId` | Account |
| Reconciliation group | `transactionIds[]` | Ledger transactions |
| Reconciliation bank row | `matchedTransactionId(s)` / `matchedGroupId` | Transaction(s) / match group |
| Joint adjustment/allocation | `billId` / `jointBillId` | Joint bill |
| Sinking bucket | `accountId` | Asset account |
| Sinking bucket / planner item | linked planner/bucket/fund IDs | Related savings records |
| Savings fund | `linkedAccountId`, `legacyBucketId`, `legacyPlannerItemIds[]` | Account and legacy records |

### ID quality

IDs are not a uniform UUID scheme. Observed generators include:
- timestamp strings (`Date.now().toString()`);
- `generateUniqueTransactionId(prefix)` for transactions and related records;
- timestamp plus random suffixes;
- semantic prefixes such as `sfb_`, `stmt_batch_`, `iex-`, `iev-`, `joint_alloc_`, `vbca_`, and `vbcr_`.

Before relational migration, uniqueness and collision handling must be audited for every generator. Existing IDs must be preserved during migration; new cloud IDs must not break references or undo/restore semantics.

## 6. Mutation and persistence pathways

### 6.1 Central write

`saveData()` is the main persistence boundary. Source inspection found hundreds of call sites across:
- account create/edit/archive/delete;
- transaction create/edit/delete, transfers and balance effects;
- debt payment create/convert/delete and interest charges;
- calendar bill create/edit, recurring occurrence generation and payment linking;
- zero-based budget templates and tracking;
- sinking funds, unified savings funds and variable-bill reserves;
- joint bills, adjustments and e-Transfer allocation;
- statement imports, matching, unmatching and reconciliation;
- category, vendor and import rules;
- monthly close, year-end close and integrity exception events;
- appearance, dashboard, ledger and other preferences stored inside `state`.

The audit enumerated 80+ distinct top-level state properties referenced by code, including properties initialized after the default object is created. The precise complete call graph remains to be generated.

### 6.2 Non-central writes and side effects

- Startup migrations mutate the in-memory state and persist through `saveData()`.
- Some UI preferences are written directly to separate localStorage keys.
- Backup file-handle metadata is written to IndexedDB.
- Undo captures serialized state snapshots and restores by replacing the in-memory `state` object, then calls `saveData()`.
- Statement import keeps pending rows in a separate in-memory variable while the active batch is persisted into `state.statementReconciliation`.
- Balance effects update account balances as part of transaction/debt/transfer workflows. A cloud repository cannot treat a transaction insert as the only mutation in those workflows without explicitly preserving the related balance semantics.
- Restore replaces the operational state after preview/validation. A cloud migration must not reuse this destructive replace behaviour without an explicit, versioned, reversible migration operation.

## 7. Financial integrity constraints confirmed in source

The handoff's non-negotiable rules remain consistent with source workflows:

- Internal transfers are represented as one transfer transaction with source and destination account IDs; balance effects are applied to both sides. They must not be treated as income or expense.
- Debt payments have a funding-account cash movement and a separately recorded principal reduction on the liability. The payment record and transaction are linked and their amounts/splits are validated before deletion.
- Interest charges are separate transactions with zero principal and an interest amount.
- Calendar bill payments link to existing transactions; converting an existing expense to a debt payment preserves its transaction ID and bank movement rather than creating a duplicate.
- Sinking-fund and variable-bill reserve allocations are virtual allocations; actual bank cash movement remains represented by account transactions/transfers.
- Reconciliation uses explicit statement-row, group and transaction relationships. Deleting or editing linked financial records can be blocked until reconciliation links are repaired.
- Budget and paycheque plan snapshots distinguish planned allocations from actual ledger activity.

## 8. Critical risks and architecture implications

### R1 — Schema mismatch can overwrite an unrecognized local payload (critical)

The loader accepts the primary localStorage payload only if `schemaVersion === 2`. Otherwise it returns `null`, initializes the default state, and startup later calls `saveData()` to the same key. The restore validator warns on version mismatch, but the ordinary startup loader does not preserve or quarantine the rejected raw payload.

**Required safeguard:** Before changing persistence, add a non-destructive loader that retains the original raw JSON, distinguishes missing/corrupt/unsupported/newer/older schema cases, and blocks automatic blank-state writes when an existing payload cannot be safely interpreted. This should be a separate, reviewed code change with regression tests.

### R2 — One large state document creates whole-document write and concurrency risks

Whole-state serialization is simple for a single browser but unsuitable as the long-term multi-device synchronization unit. Concurrent edits can overwrite unrelated changes. A repository abstraction and record-level change model are needed.

### R3 — Related records must change atomically

Transactions, accounts, debt payments, calendar bills, reconciliation matches and savings records have cross-record invariants. Database transactions or equivalent atomic commands are required for multi-record workflows.

### R4 — Some persisted state is preference, not financial domain data

Separate user-interface preferences from financial entities. Decide which preferences sync across a user's devices and which remain device-local. Do not migrate browser file handles to the cloud.

### R5 — ID formats and historical references are heterogeneous

Preserve legacy identifiers and relationships. Do not regenerate IDs during import. Build a referential-integrity validator and orphan report before writing any cloud rows.

### R6 — Startup has write side effects

The current startup path normalizes and migrates state automatically. Cloud startup must not run client-side migrations independently on multiple devices. Schema migrations should be controlled, versioned and serialized.

## 9. Proposed logical migration domains (not final database schema)

This is a domain grouping for further analysis, not an approved schema:

1. **Identity and ownership:** user/profile and household/workspace ownership boundary.
2. **Accounts:** asset/liability accounts and account metadata.
3. **Ledger:** transactions and transaction extensions (transfer, debt payment, refund, reversal).
4. **Scheduling:** calendar bill roots and occurrences, with recurrence links.
5. **Debt:** debt payment records and explicit transaction/account relationships.
6. **Budgeting:** monthly templates, paycheque cycles, item tracking and pool tracking.
7. **Savings:** unified savings funds, legacy references, activity/history, variable-bill cash reserves.
8. **Household:** joint bills, adjustments, settlement allocations and mappings.
9. **Reconciliation:** import batches, statement rows, match groups and transaction links.
10. **Rules and taxonomy:** categories, subcategories, merchant/vendor/import rules and counterparty directories.
11. **Close and integrity:** exception register/events, monthly/yearly snapshots, close history.
12. **Preferences:** syncable user preferences versus device-local UI preferences.
13. **Recovery and migration metadata:** source backup fingerprint, import batch, schema version, migration status, checksums, audit events.

## 10. Work remaining before schema approval

This Phase 1 audit is a structural inventory, not yet a complete field-by-field data dictionary or migration specification. The next source-audit pass must:

1. Enumerate every field for each persisted record type, including optional/legacy fields, using all create/edit/import/restore paths.
2. Inspect every ID generator and document uniqueness, immutability and reference semantics.
3. Trace every write path and distinguish domain mutations from presentation preferences.
4. Map all cross-record invariants and identify operations requiring atomic transactions.
5. Inspect the complete backup validation/restore and CSV/PDF import pathways.
6. Define data classification, ownership, deletion, retention and audit requirements.
7. Produce migration validation queries/checklists, rollback strategy and acceptance tests.

**No cloud provider, schema, user model, offline mode or production migration has been selected or implemented by this audit.**
