# FinHub Cloud Migration — Phase 5: Canonical Data Dictionary & Validation Contract

**Branch:** `cloud-migration/audit-foundation`  
**Source baseline:** `index.html` v430 plus the two exact household-settlement modules loaded by that source:
- `js/household-settlement-reconciliation.js` at `38a79ed2f35d332079ffabcef7e1d1738e5f25a7`
- `js/household-settlement-ui.js` at `10d8a99c4a0883c357368210339e19c9c7149842`

**Status:** proposed migration contract for review; documentation only. This is not an approved database schema and no application or production data has been changed.

## 1. Purpose and modelling rules

The existing application stores a single serialized state object, but its contents behave like a relational financial system. Cloud migration must preserve that relationship graph and the distinction between actual financial postings, planning data, virtual allocations, reconciliation metadata, and immutable historical evidence.

The following rules govern this draft:

1. **Preserve legacy identity.** Keep every existing ID as a `legacy_id` or stable source ID. New cloud IDs must be generated collision-safely and must not rewrite legacy references during initial migration.
2. **One financial event, one cash effect.** A transfer, debt payment, scheduled bill payment, household settlement, statement match, and virtual savings allocation each have different posting semantics. Do not duplicate account effects when converting links.
3. **Money is integer minor units in the cloud contract.** Use integer cents for CAD amounts, with explicit currency. Existing dollar-decimal fields and cent fields require field-specific, audited conversions; do not blindly multiply every numeric field by 100.
4. **Preserve source meaning.** Keep signed statement amount, positive transaction amount, transaction direction, and account balance effect as distinct concepts.
5. **History is not a projection.** Preserve original events and close snapshots. Current balances, current fund positions, and latest close projections must not replace their historical sources.
6. **No destructive repair during import.** Broken or ambiguous references become diagnostics. The migration must not silently delete, merge, invent, or re-link financial records.
7. **Idempotent migration.** Re-running the same migration batch against the same source fingerprint must not duplicate records or postings.

## 2. Canonical entity dictionary

The tables below describe fields observed in the source or required by the proposed cloud contract. “Observed” means present in current FinHub source; “proposed” means a migration envelope or constraint to add, not a field currently stored in the browser payload.

### 2.1 Account

| Field | Type / unit | Requirement | Meaning / validation |
|---|---|---|---|
| `id` | string | Observed, required | Preserve exact account ID; unique across accounts |
| `name` | string | Observed, required | Display name; not an identity key |
| `type` | enum | Observed, required | `asset` or `debt`; validate supported values |
| `individualType` | string/enum | Observed, optional | Asset subtype such as chequing/savings |
| `balance` | decimal currency | Observed, required in legacy | Current stored balance; convert with currency-aware rounding and reconcile against opening/activity |
| `interestRate` | decimal percent | Observed, optional | Asset rate |
| `apr`, `aprHistory[]` | decimal percent / records | Observed for debt | Preserve historical rate changes and effective dates |
| `startBal`, `minPay`, `aprAfterChange`, `aprChangeDate`, `dueDay`, `dueWeekendRule`, `paymentMethod`, `limit`, `notes` | mixed typed fields | Observed for debt | Preserve exact debt terms; validate field-specific ranges |
| `hidden` | boolean | Observed, optional | UI visibility only |
| `archived`, `archivedAt` | boolean, timestamp | Observed, optional | Reversible lifecycle state; must not delete history |
| `actualBalance`, opening/history fields | currency/date/history | Observed where present | Statement balance or balance evidence; retain separately from calculated balance |
| `created_at`, `updated_at` | timestamp | Proposed | Server-managed timestamps; do not replace historical source dates |

**Constraints:** account ID unique; balance values finite; debt-only fields belong only to debt accounts; references from transactions, debt payments, savings funds, Calendar, and statement batches must resolve. Archived accounts remain valid historical reference targets.

### 2.2 Transaction

| Field | Type / unit | Requirement | Meaning / validation |
|---|---|---|---|
| `id` | string | Observed, required for new cloud writes | Existing legacy data can contain missing IDs (backup validator warns); new records require unique IDs |
| `date` | date-only string | Observed, conditionally required | Financial date; undated historical records must be preserved and flagged |
| `type` | enum/string | Observed, required | Expense, Income, Transfer, Debt Payment, Debt Payment Reversal, Interest Charge, Reversal, and supported custom types |
| `amount` | decimal currency | Observed | Legacy amount representation; preserve sign and semantics exactly during conversion |
| `accountId` | account FK | Observed, usually required | Account whose ledger activity this transaction represents |
| `vendor`, `desc`, `bankDescription` | strings | Observed, optional | Distinct normalized vendor, user description, and bank/source description |
| `category`, `subcategory` | strings and/or IDs | Observed | Preserve names and any stable category IDs; legacy category matching may use names |
| `source` | string/enum | Observed, optional | Origin such as statement import, Calendar payment, or household settlement legacy marker |
| `transferToAccountId` | account FK | Observed for internal transfer | Destination account; must differ from source; type must be Transfer |
| `externalTransferDirection` | enum | Observed for external transfer | `in` / `out`; not an internal transfer link |
| `debtAccountId`, `debtPaymentId` | account/payment FK | Observed for debt payment | Preserve link to liability and debt-payment detail |
| `debtPrincipalAmount`, `debtInterestAmount` | currency | Observed | Split payment; principal affects liability, interest does not |
| `calendarBillId`, `paymentTransactionIds[]` (on Calendar) | FK links | Observed | Scheduled payment link; maintain reciprocal consistency |
| `refundOfTransactionId`, `reversalOfTransactionId`, `isReversal` | transaction FK/boolean | Observed | Refund/reversal lineage; validate no self-link or invalid reversal chain |
| `refundKind` | enum/string | Observed on linked expense offsets; optional for legacy | `Refund` (merchant) or `Reimbursement` (person); older records may contain the combined legacy label. Both use the same linked-expense offset and partial-capacity rules |
| `reimbursementExpectedCents` | integer cents | New optional field on original expense | Total expected from other people across partial reimbursements; received reimbursement offsets are summed separately and outstanding = expected − net received. Not a cash posting or income |
| `statementMatchId`, `statementMatchGroupId`, `transferStatementMatches[]` | reconciliation links | Observed | Preserve per-account transfer match sides and group links |
| `statementMatchNeedsReview`, `reconciledAt` | boolean/timestamp | Observed | Exception and reconciliation state |
| `splits[]`, tax/household extensions | structured records | Observed where present | Preserve component-level reporting and attribution without flattening |

**Constraints:** unique transaction ID; valid account reference where supplied; internal transfer source and destination are distinct asset accounts; debt payment links point to both the relevant debt account and debt-payment record; refund/reversal links resolve and do not self-reference; statement match references are reciprocal. Amount and balance effects must be validated by transaction type, not by amount sign alone.

### 2.3 Debt payment

| Field | Type / unit | Requirement | Meaning / validation |
|---|---|---|---|
| `id` | string | Observed, required for new writes | Unique payment ID; existing helper may create a prefixed ID |
| `accountId` | account FK | Observed, required | Debt/liability account |
| `fundingAccountId` | account FK | Observed, required for normal payment | Asset account funding the cash movement |
| `transactionId` | transaction FK | Observed, required | One linked cash transaction |
| `date`, `desc` | date/string | Observed | Payment context |
| `amount` | currency | Observed | Total cash payment |
| `principalAmount`, `interestAmount` | currency | Observed | Principal + interest must reconcile to total payment, subject to explicit adjustment/reversal semantics |
| `paymentType` | enum/string | Observed | Debt payment classification |
| `debtBalanceSignBefore` | sign marker | Observed | Needed to correctly reverse principal against liability sign convention |
| `source` | string | Observed | e.g. Calendar bill payment |

**Constraints:** linked transaction and payment must agree on IDs, amount, principal, interest, debt account, funding account, date, and payment type. Reversal/deletion must reverse the cash effect and principal effect exactly once.

### 2.4 Calendar bill / scheduled item

| Field | Type / unit | Requirement | Meaning / validation |
|---|---|---|---|
| `id` | string | Observed, required | Stable occurrence/root identity |
| `type` | enum | Observed, required | expense, income, debt, etc. |
| `date` | date-only | Observed, required | Scheduled date |
| `amount`, `principalAmount` | currency | Observed | Scheduled amount and debt principal context |
| `accountId`, `debtAccountId`, `relatedDebtAccountId` | account FK | Observed, optional by type | Funding/liability relationships |
| `paid`, `linkedTransactionId`, `paymentTransactionIds[]` | boolean/FK array | Observed | Payment state and one-to-many partial payment history |
| `recurring`, `recurrenceRootId`, `recurrenceAnchorDate`, `recurrenceSlotDate`, `recurrenceGenerated` | enum/string/date/boolean | Observed | Root/occurrence lifecycle |
| `recurrenceSkipDates[]`, `recurrenceEndDate`, `recurrenceOccurrenceDeleted` | date array/date/boolean | Observed | Skipped slots, exclusive end cutoff, deleted occurrence marker |
| `recurrenceFutureAmount`, `recurrenceFutureVendor`, `recurrenceFutureDesc`, `recurrenceFuturePrincipalAmount` | mixed | Observed | Future defaults on root |
| `amountMode`, `amountConfirmed`, `amountNeedsReview` | enum/boolean | Observed | Variable amount confirmation state |
| `householdSettlementManaged`, `householdSettlementAllocations[]` | boolean/linked allocation records | Observed | Calendar projection of household settlement allocations; not a new cash posting |

**Constraints:** unique `id`; unique generated occurrence key (root ID, slot date); payment transaction links resolve; generated occurrence must not inherit paid/linked state from root; recurrence end and skip semantics preserved.

### 2.5 Joint bill and household settlement

**Joint bill observed fields:** `id`, `ym`, `name`, `amount`, `splitPct`, optional `date`, optional `linkedCalendarBillId`. Joint adjustments are separate records and affect obligation in integer cents.

**Settlement record observed fields:**

| Field | Type / unit | Requirement | Meaning / validation |
|---|---|---|---|
| `id` | string | Observed, required | Generated as `hhs_...`; unique |
| `ym` | YYYY-MM | Observed, required | Household obligation month |
| `date` | date-only/string | Observed | Date of linked bank withdrawal |
| `bankTransactionId` | transaction FK | Observed, required | Existing external e-Transfer withdrawal; one active settlement per bank transaction |
| `accountId` | account FK | Observed, required in saved record | Funding account of linked withdrawal |
| `allocations[]` | records | Observed, required non-empty | Unique joint bill per settlement; each item has `jointBillId` and positive integer `amountCents` |
| `createdAt` | timestamp | Observed | Creation time |
| `status` | enum | Observed | `active`, `reversed`, or legacy/void state |
| `reversedAt`, `reversalReason` | timestamp/string | Observed on reversal | Reversal metadata |

**Settlement rules observed:** links an already existing external e-Transfer withdrawal; does not create a bank transaction or post account balance effects. The withdrawal must be positive, must not be a refund/reversal/duplicate, and must not be an ordinary purchase or internal transfer. Allocation amounts are positive safe integer cents, each bill may appear once, total allocations cannot exceed the withdrawal, and an allocation cannot exceed the remaining bill share after active settlements, adjustments, and applied credit. The bank transaction can only be linked to one active settlement.

### 2.6 Household settlement credit event

| Field | Type / unit | Requirement | Meaning / validation |
|---|---|---|---|
| `id` | string | Observed, required | Generated as `hhc_...`; unique |
| `type` | enum | Observed, required | `refund` or `application` |
| `transactionId` | transaction FK | Observed, required | Existing ledger transaction; refund expects Income, application expects Expense |
| `settlementId` | settlement FK | Observed, required | Active settlement that created the receivable |
| `amountCents` | integer cents | Observed, required | Positive safe integer, bounded by unused source settlement credit |
| `jointBillId` | joint bill FK/string | Observed, required for application | Bill receiving the credit; empty for refund |
| `createdAt` | timestamp | Observed | Creation time |
| `status` | enum | Observed | `active`, `reversed`, or void |
| `reversedAt`, `reversalReason` | timestamp/string | Observed on reversal | Reversal metadata |

**Important validator gap:** the current core verifies that the linked transaction exists and has the expected transaction type, but it does not verify that the linked transaction amount equals or exceeds the credit-event amount. It also validates available credit globally and per source settlement. Cloud validation should require a clear amount/transaction relationship, with an explicit rule for partial refunds/applications, before writes are enabled.

Reversing a settlement marks all active credit events sourced from it as reversed. Reversing an individual credit event leaves the linked ledger transaction unchanged. These are association/receivable events, not additional cash postings.

### 2.7 Statement batch, row, and match group

**Batch envelope observed:** `batchId`, `accountId`, `startDate`, `endDate`, `rows[]`, `statementEndDate`, `statementOpeningBalance`, `statementClosingBalance`, `updatedAt`. Archived batch summary stores ID, account, date range, row count, and archive timestamp, but not full rows.

**Statement row observed:** `id`, `date`, `bankDescription`, `description`, positive `amount`, signed `signedAmount`, `type`, `accountId`, `status`, optional import defaults and match links. CSV import also supports explicit vendor/category/subcategory/debt account/payment classification/principal/interest/transfer-to/transfer-from.

**Group observed:** `id`, `accountId`, `direction`, `bankRows[]`, `transactionIds[]`, `total`, `matchedAt`, `active`. Bank row records contain `id`, `date`, `description`, `amount`, `type`.

**Constraints:** batch/account references resolve; row IDs unique within a batch and globally unique in the cloud table; match groups reference extant rows and transactions; row-to-group and transaction-to-group links agree; transfer matches are scoped by account side; imported status cannot be created without a committed transaction; pending preview rows remain non-posting.

### 2.8 Savings fund and virtual allocation

**Unified fund observed fields:** `id`, `legacyBucketId`, `legacyPlannerItemIds[]`, `name`, `classification`, `linkedAccountId`, `balanceMode`, `balanceCents`, `targetCents`, `targetDate`, `monthlyCents`, `splitMode`, `split[]`, `history[]`, `status`, `createdAt`, `modifiedAt`, `legacyRefs`, optional `migrationReviewRequired`.

`balanceMode='dedicated'` means the fund reads its balance from a real linked asset account and `balanceCents` is null; `balanceMode='shared'` means the fund has its own virtual `balanceCents` inside a shared real account. This semantic distinction prevents counting the same cash twice.

**Sinking bucket history:** the legacy bucket has an ID, name, balance, optional target/account/archive metadata, and history entries. Activity types include opening/allocation/release/transfer-out/transfer-in; transfer pair records share a `transferId`. These are virtual allocation events, not bank transactions.

**Variable reserve structures are distinct:**
- `variableExpenseReserveLedger`: `version`, `startPeriod`, `openingOverrides[period][plannerItemId]`.
- `variableBillReserveHistory[plannerItemId][period]`: versioned opening balance, funding, paid, closing balance, funding period/target period, and prior-period settlement data.
- `variableBillCashLedger`: `version`, `items[plannerItemId]`; item entry has `accountId`, `openingBalance`, `allocations[]`, `releases[]`, `startDate`.
- `zbbTemplates[period].savings[]`, `variable[]`, `variableBills[]`: planned allocation projections and item metadata.
- `zbbTracking` and `zbbPoolTracking`: per-period/cycle tracking and saved pool plan state.

**Constraints:** no name-only merges; dedicated fund account references must resolve to asset accounts; virtual fund allocations cannot create bank postings; paired transfer events must have matching `transferId` and equal/opposite amounts; preserve legacy history and planner references.

### 2.9 Close history and snapshots

**Close event observed:** `id`, `sequence`, `periodType` (`monthly`/`yearly`), `periodKey`, `eventType` (`closed`/`reopened`), `occurredAt`, `reason`, `previousEventId`, exact `snapshot`, optional `legacyKey`.

**Monthly snapshot observed:** `period`, `periodEndDate`, `closedAt`, `revision`, `status`, `balanceExceptions[]`, `income`, `expenses`, `transactionCount`, `unmatched`, `checklist`, `outstandingItems[]`, `accountBalances[]`, `budgetPlanSnapshot`, `budgetActualSnapshot`, `lastCloseEventId`.

**Monthly budget plan snapshot:** schema version, status, period, capturedAt, source, exact cloned template, paycheque tracking, paycheque pool tracking, variable pool categories, paycheque plan breakdown. Per-cycle breakdown records planned-only income/bills/variable/debt/savings/allocations/remaining cents and variable pool state. Actuals are explicitly not attributed to paycheques.

**Monthly budget actual snapshot:** schema version, status, period, capturedAt, source, rows, findings, and summary counts/totals. Captured rows include section/name/budgetCents/actualCents/status; findings include type/level/text and relevant amounts/counts. An unavailable snapshot remains explicitly unavailable; it is not reconstructed later.

**Year-end snapshot observed:** `year`, `periodEndDate`, `closedAt`, `revision`, `status`, `balanceExceptions[]`, `checklist`, `income`, `expenses`, `transactionCount`, `unmatched`, `monthlyCloseCoverage`, `accountBalances[]`, `outstandingItems[]`, `lastCloseEventId`.

**Constraints:** close event IDs unique; sequence unique and increasing within a period; previous-event chain continuous; event snapshots immutable; current monthly/yearly snapshot projections must equal the latest event projection but cannot overwrite the history.

### 2.10 Categories, planner, and rules

| Collection | Observed shape | Migration treatment |
|---|---|---|
| `categories[]`, `debtCategories[]`, `incomeCategories[]` | name, subcategories; subcategory may be string or object with name/limit/rollover and optional ID | Preserve names, order, limits, rollover, IDs, and legacy string variants; avoid name-based destructive consolidation |
| `zbbTemplates[period]` | incomes, bills, variable, debts, savings; period-specific planning items | Planning projections, not ledger postings; preserve period keys and item IDs |
| `zbbTracking[period]` | paycheque tracking | Preserve exact per-cycle state |
| `zbbPoolTracking[period]` | pool budget, allocations, initialized/saved plan metadata | Preserve current and saved plan separately |
| `importRules[]` | match text, type/category/subcategory and debt/transfer mapping fields; category IDs may be added | Preserve both category names and IDs; do not re-run rules on historical transactions during migration |
| `statementCsvMappings{}` | header signature to column mapping | User import preference; may be user-scoped rather than shared financial data |
| `merchantRules[]`, `incomeVendorRules[]`, `vendorCleanupRules[]` | matching/normalization rules | Preserve order, match fields, targets, and enabled state where present |
| `jointMetaData{}`, `jointAdjustments[]`, `jointExpenseMappings{}` | monthly settings, adjustment events, mappings | Preserve month key and bill references; signed credits/adjustments must retain sign/type |

## 3. Proposed migration envelope

The source payload should be imported as a versioned migration package, not written directly into normalized tables without a staging step.

| Field | Type | Purpose |
|---|---|---|
| `migration_id` | UUID | Identifies one migration attempt |
| `source_namespace` | string | Exact local storage namespace / product build |
| `source_schema_version` | integer | Legacy payload schema version |
| `source_fingerprint` | string | Cryptographic digest of exact source bytes |
| `source_exported_at` | timestamp | Export timestamp, if known |
| `source_record_counts` | JSON object | Counts by collection before transformation |
| `mapping_version` | string | Version of transformation rules |
| `validation_version` | string | Version of validator |
| `status` | enum | staged, validated, blocked, committed, rolled_back |
| `diagnostics` | JSON array | Warnings/errors with collection, legacy ID, rule, and detail |
| `created_at`, `updated_at` | timestamps | Server timestamps |
| `committed_at`, `rolled_back_at` | timestamps | Migration lifecycle evidence |

Staging must retain an immutable raw payload reference and transformed staging rows. A migration is committed only after the user has reviewed the preview, all blocking errors are resolved, counts and monetary totals reconcile, and the commit operation is idempotently recorded.

## 4. Read-only validator contract

The validator must run before any cloud write and return a deterministic report. It must not repair data.

### Hard failures (block migration)

- Invalid JSON or unsupported payload envelope.
- Missing required top-level financial collections or malformed collection types.
- Duplicate non-empty primary IDs in accounts, transactions, debt payments, Calendar items, settlements, credit events, statement batches/rows/groups, savings funds/buckets, or close events.
- Invalid/non-finite monetary values; unsafe integer cents; unsupported currency precision; negative amounts where the domain requires positive amounts.
- Invalid enum/type values where they change posting semantics.
- Impossible self-links, internal transfer to same account, or transfer destination on a non-transfer transaction.
- A migration transformation that would create duplicate cash postings or change a transaction's net account effect.
- Non-idempotent root/slot occurrence key collision or conflicting records for the same key.
- Conflicting settlement use of the same active bank transaction.
- Settlement allocations that exceed source withdrawal, bill obligation, or available credit.
- Credit events that exceed source settlement credit or apply beyond bill outstanding balance.
- Close event chain corruption, duplicate sequence, or conflicting snapshots.

### Warnings (allow staging, require review)

- Missing legacy transaction IDs where source compatibility requires preserving a record.
- Missing/orphan references to accounts, transactions, debt payments, Calendar items, joint bills, or statement rows.
- Undated historical transactions or balance evidence.
- Legacy category strings without stable IDs.
- Unlinked planner savings balances, allocation-only savings lines, or ambiguous fund identity.
- Archived account with linked historical activity.
- Statement batches with overlap/duplicate candidates, unmatched rows, incomplete statement totals, or unsupported parser provenance.
- Close snapshot marked incomplete/unavailable or historical account balance not calculable.
- Legacy schema version mismatch that is safely transformable.
- External/local preferences mixed into the financial state payload.

### Required reconciliation checks

1. **Account balance roll-forward:** opening + signed cash activity + documented adjustments = current balance, with debt liability principal handled separately.
2. **Transfer pair integrity:** one source outflow and one destination inflow, equal amounts, no duplicate destination posting.
3. **Debt payment integrity:** funding cash effect = total payment; liability effect = principal only; principal + interest = payment total; linked debt payment and transaction agree.
4. **Calendar payment integrity:** payment IDs resolve; payment totals/status/remaining amount reconcile; partial payments remain separate.
5. **Statement integrity:** signed bank rows, transaction amount/direction, account, and match group totals reconcile exactly in cents; pending rows create no ledger effect.
6. **Household settlement integrity:** linked withdrawal exists and is eligible; allocation totals reconcile; credit events reference active source settlement and correct existing ledger transaction; Calendar links are projections only.
7. **Savings integrity:** virtual balances reconcile to activity history; dedicated-account funds do not create a second balance; paired transfer events balance.
8. **Close integrity:** event sequence and chain valid; exact snapshots preserved; latest projection matches latest event.
9. **Count and fingerprint integrity:** source and transformed counts recorded; every source record accounted for as migrated, intentionally excluded with reason, or blocked.

### Report format

Each diagnostic should contain:
- `severity`: error / warning / info
- `rule_id`: stable machine-readable rule code
- `collection`
- `legacy_id` (nullable)
- `related_ids[]`
- `message`
- `source_path` (JSON path or legacy field)
- `suggested_resolution` (guidance only; no automatic fix)

Summary must include counts by collection, records migrated/blocked, monetary totals by currency and transaction domain, duplicate IDs, missing references, orphan references, unmatched statement rows, unresolved fund mappings, and snapshot-chain errors.

## 5. Current backup validator coverage versus required coverage

The existing JSON backup validator already checks required collection types, duplicate account and transaction IDs, transaction amount validity, basic account references, transfer destination references/self-transfer, debt payment IDs, reversal/refund lineage, and object validity for Calendar items/categories/joint bills/net worth snapshots. It warns about missing transaction IDs, orphan transactions, debt account/payment references, reversal/refund issues, and schema version mismatch.

It does **not** currently provide the full cloud migration contract above. In particular, the inspected validator does not validate all collection primary keys, full reciprocal Calendar payment links, household settlement and credit-event invariants, statement batch/group graph consistency, savings history/transfer pairs, recurring root-slot uniqueness, close event-chain continuity, currency metadata, or monetary roll-forward. Do not describe the existing Data Health or backup validator as a complete migration validator.

## 6. Migration gates

| Gate | Required evidence | Decision |
|---|---|---|
| G0 — Source capture | Raw backup, namespace/build, source fingerprint, backup preserved | No transformation without it |
| G1 — Structural validity | Required collections, supported legacy version, unique IDs | Block on structural failure |
| G2 — Relationship integrity | Full FK/reference graph, reciprocal links, no ambiguous repair | Block on unresolved financial-link ambiguity |
| G3 — Monetary integrity | Currency-aware cents conversion, account roll-forward, transfer/debt/settlement reconciliation | Block on unexplained variance |
| G4 — Historical integrity | Close snapshots, APR history, recurrence history, reversals, statement evidence preserved | Block on missing historical evidence |
| G5 — User preview | Counts, warnings, proposed mappings, excluded records, totals, rollback plan shown | Explicit approval required |
| G6 — Atomic commit | Idempotency key, transaction boundary, durable commit record | Commit once; safe retry |
| G7 — Post-commit verification | Re-read cloud state, compare counts/IDs/totals, retain source backup | Do not retire local data until passed |

## 7. Open decisions / not approved

- Cloud provider, database, authentication model, tenancy/household sharing model, offline-first strategy, and synchronization conflict policy are not selected here.
- Whether categories, vendor rules, import mappings, dashboard preferences, and planner templates are personal-user or household-shared data remains a product decision.
- Retention and deletion policy for permanently deleted accounts and transactions is not approved.
- The household credit event amount-to-transaction validation gap must be resolved.
- Legacy payloads with schema versions other than 2 are currently rejected by the source loader and may be replaced by a fresh state on startup. This remains a critical pre-migration preservation issue from Phase 1.
- This dictionary is the first canonical draft, not a claim that every optional extension field in the full application has been exhaustively enumerated.

## 8. Phase 6 recommendation

Before selecting infrastructure, build a static, read-only validator against representative exported backups and a field-level inventory generated from the full source. Then review its diagnostics against known real-world records. Only after the validator is trusted should the project compare cloud architectures and produce a migration design. Keep implementation out of scope until that design is reviewed and approved.
