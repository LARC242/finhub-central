# FinHub Cloud Migration — Phase 6: Validation Test Plan & Evidence Requirements

**Branch:** `cloud-migration/audit-foundation`  
**Scope:** translate the Phase 5 validation contract into a repeatable read-only test programme.  
**Status:** test plan only. No production backup has been inspected and no validator code has been added to the application.

## 1. Why this phase exists

The source audit and data dictionary now describe the principal financial entities and their relationships. The next risk is assuming that the rules are correct without running them against representative saved data.

The current application backup validator is a useful starting point, but it does not validate every domain-specific relationship. The migration must be tested against actual FinHub exports, including older data and known edge cases, before an infrastructure or schema decision is treated as ready.

This document defines the evidence required and the expected outcomes. It does not claim that these tests have already passed.

## 2. Test input requirements

### Required fixtures

| Fixture | Purpose | Privacy / preparation |
|---|---|---|
| Current valid JSON backup | Establish actual collection shapes, IDs, links, totals, and optional fields | Prefer a copy; redact names/vendors if desired but preserve link IDs and amounts consistently |
| Older supported JSON backup | Confirm compatibility defaults and older optional fields | Keep original schema version and all IDs |
| Backup with recurring Calendar history | Validate roots, generated occurrences, skips, deleted slots, paid links | Preserve recurrence root/slot and transaction references |
| Backup with statement reconciliation | Validate active/archived batches, rows, groups, transfers, imported transactions | Preserve batch/row/group/transaction relationships |
| Backup with debt payment history | Validate principal/interest and linked liability/funding accounts | Preserve split totals and sign convention |
| Backup with savings/reserve activity | Validate virtual balances, paired transfers, dedicated-account funds | Preserve event sequence and account links |
| Backup with household settlement and credit events | Validate source withdrawal, allocations, refunds/applications, reversals | Preserve settlement/bill/transaction links |
| Backup with monthly and year-end closes | Validate snapshot immutability and event chains | Preserve exact historical snapshots |

### Safe handling

- Use a copy of the JSON export, never the only copy.
- Do not upload passwords, banking credentials, account numbers, full statement PDFs, or unrelated personal documents.
- Names and descriptions can be replaced with neutral labels, provided repeated values remain consistently mapped.
- If amounts are changed, change linked values consistently so the accounting equations remain meaningful.
- Do not remove IDs or links to anonymize the data; doing so destroys the relationship evidence the audit needs.
- Keep the original backup offline and unchanged.

A representative backup is necessary for empirical validation. Synthetic fixtures can test individual rules, but cannot establish that the live FinHub export contains no undocumented fields or legacy shapes.

## 3. Test suites and expected results

### A. Payload and structural integrity

| ID | Test | Expected result |
|---|---|---|
| STR-001 | Valid current backup | Accepted for staging; source fingerprint and collection counts recorded |
| STR-002 | Invalid JSON | Hard failure; no transformation or writes |
| STR-003 | Missing required collection | Hard failure with exact collection name |
| STR-004 | Collection has wrong type (object instead of array, etc.) | Hard failure; no silent coercion |
| STR-005 | Older supported schema with known optional omissions | Accepted with explicit compatibility diagnostics |
| STR-006 | Unsupported schema version | Blocked/quarantined; raw source preserved; never replaced by a fresh default state |
| STR-007 | Unknown optional property | Preserved in raw source and surfaced for inventory; not silently discarded |
| STR-008 | Empty collections and null optional fields | Handled according to documented field-level optionality |

### B. IDs and relationships

| ID | Test | Expected result |
|---|---|---|
| REL-001 | Duplicate account ID | Hard failure |
| REL-002 | Duplicate transaction ID | Hard failure |
| REL-003 | Missing legacy transaction ID | Warning; record preserved with deterministic staging identity, not silently omitted |
| REL-004 | Transaction references missing account | Warning / blocked if the missing account changes cash effect; no auto-link |
| REL-005 | Internal transfer points to same account | Hard failure |
| REL-006 | Transfer destination missing | Warning or hard failure according to whether posting reconstruction is required; never create destination account |
| REL-007 | Transaction has transfer destination but non-transfer type | Hard failure or explicit review; do not infer conversion |
| REL-008 | Debt payment references missing transaction/account | Blocking diagnostic; preserve both source records |
| REL-009 | Refund/reversal self-link | Hard failure |
| REL-010 | Calendar payment link has missing transaction | Warning requiring manual review |
| REL-011 | One transaction linked to multiple incompatible Calendar items | Blocking relationship conflict |
| REL-012 | Duplicate root + recurrence slot | Hard failure if records conflict; exact duplicate may be deduplicated only with explicit reviewed rule |

### C. Monetary and balance integrity

| ID | Test | Expected result |
|---|---|---|
| MON-001 | Decimal dollar amount converts to cents | Exact expected integer cents |
| MON-002 | Fractions of a cent | Blocked or explicitly quarantined; never rounded silently |
| MON-003 | Unsafe integer cents | Hard failure |
| MON-004 | Negative amount in positive-only allocation field | Hard failure |
| MON-005 | Account opening + signed activity = current balance | Exact match or diagnostic variance |
| MON-006 | Internal transfer source and destination effects | Equal/opposite amount; no duplicate posting |
| MON-007 | Debt payment total = principal + interest | Exact match under documented sign rules |
| MON-008 | Debt payment funding account effect | Cash decrease equals payment total |
| MON-009 | Debt liability effect | Liability changes by principal only |
| MON-010 | Reversal of debt payment | Cash and principal effects restored exactly once |
| MON-011 | Currency missing or inconsistent | Blocking diagnostic; do not assume currency from locale |
| MON-012 | Signed statement amount vs positive transaction amount | Direction and absolute amount reconcile without losing source sign |

### D. Statement reconciliation

| ID | Test | Expected result |
|---|---|---|
| STM-001 | Active batch with pending rows | Rows remain pending; no ledger postings |
| STM-002 | Archived batch metadata | Batch summary preserved separately from full active rows |
| STM-003 | One-to-one matched row | Reciprocal row/transaction links validate |
| STM-004 | Grouped bank rows and ledger transactions | Bank total equals ledger total in cents |
| STM-005 | Group missing one transaction reference | Blocking graph diagnostic |
| STM-006 | Transfer has source-side match only | Valid partial reconciliation state preserved |
| STM-007 | Transfer has both account-side matches | Both sides point to correct accounts and rows |
| STM-008 | Same statement imported twice | Duplicate/overlap warning; no second posting from migration |
| STM-009 | Pending row marked imported without transaction | Hard failure |
| STM-010 | Imported transaction exists but row status pending | Warning for inconsistent lifecycle state |
| STM-011 | Undo after import | Exact pre-import transaction/account/match state restored |
| STM-012 | Opening/closing statement balances | Preserved as batch evidence, not added as transactions |

### E. Transaction refunds and reimbursements

| ID | Test | Expected result |
|---|---|---|
| OFF-001 | Merchant refund linked to original expense | Refund offsets the original expense, increases the receiving account, and is not income |
| OFF-002 | Reimbursement deposited to a different asset account than the original expense account | Accepted; receiving account increases while the original expense category is reduced |
| OFF-003 | Multiple partial refunds and reimbursements against one expense | All offsets share the original expense's remaining capacity; total net offsets cannot exceed the original expense |
| OFF-004 | Expected reimbursement total is greater than amounts received | Original expense shows received, expected, and outstanding amounts; expected amount creates no cash or income posting |
| OFF-005 | Reimbursement is reversed | Net received amount decreases and outstanding balance increases by the reversed amount |
| OFF-006 | Refund or reimbursement linked to another offset, reversal, or itself | Rejected or flagged for review; no automatic re-linking |

### E. Household settlement and credit

| ID | Test | Expected result |
|---|---|---|
| HHS-001 | Settlement linked to eligible existing e-Transfer withdrawal | Accepted; no new transaction or account posting |
| HHS-002 | Settlement linked to ordinary purchase | Hard failure |
| HHS-003 | Settlement linked to internal transfer/refund/reversal/duplicate | Hard failure |
| HHS-004 | Same bank transaction used by two active settlements | Hard failure |
| HHS-005 | Duplicate bill allocation within one settlement | Hard failure |
| HHS-006 | Allocation exceeds bill obligation remaining after adjustments and credits | Hard failure |
| HHS-007 | Allocations exceed source withdrawal | Hard failure |
| HHS-008 | Settlement reversal | Settlement and active dependent credit events reversed; original bank transaction remains unchanged |
| HHS-009 | Refund event linked to existing Income transaction | Accepted only when source settlement has available credit |
| HHS-010 | Application event linked to existing Expense transaction and bill | Accepted only within available credit and outstanding bill share |
| HHS-011 | Reverse individual credit event | Event reversed; original ledger transaction remains unchanged |
| HHS-012 | Credit event amount exceeds linked transaction amount | Current source validator may accept; new validator must apply an explicit reviewed amount rule |
| HHS-013 | Settlement calendar projection references missing occurrence | Warning; no automatic recreation of Calendar or bank transaction |

### F. Calendar and recurring lifecycle

| ID | Test | Expected result |
|---|---|---|
| CAL-001 | Root and generated occurrences | Distinct records with correct root/slot keys |
| CAL-002 | Generated occurrence paid state copied from root | Hard failure |
| CAL-003 | Existing root + slot key generated again | No duplicate occurrence |
| CAL-004 | Skipped recurrence date | No occurrence generated for skipped slot |
| CAL-005 | Exclusive recurrence end date | No occurrence on or after cutoff |
| CAL-006 | Deleted occurrence marker | Preserved; occurrence not silently regenerated |
| CAL-007 | Partial payment with multiple transaction IDs | Payment links and totals preserved |
| CAL-008 | Delete paid Calendar item with linked transaction | Blocked until payment reversal/unlink workflow is completed |
| CAL-009 | Debt Calendar payment | Funding cash and liability principal effects remain distinct |

### G. Savings and reserves

| ID | Test | Expected result |
|---|---|---|
| SAV-001 | Dedicated fund linked to asset account | Fund balance remains a reference to account balance; no duplicate stored cash |
| SAV-002 | Shared fund | Virtual balance is retained separately from bank account balance |
| SAV-003 | Fund name collision with different legacy IDs | No automatic merge |
| SAV-004 | Sinking transfer-out/in pair | Same transfer ID and equal/opposite cents |
| SAV-005 | Missing transfer pair | Warning/blocking diagnostic; no synthetic counterpart |
| SAV-006 | Allocation/release history | Virtual allocation only; no bank transaction created |
| SAV-007 | Variable expense reserve opening override | Correct period/item key preserved |
| SAV-008 | Variable bill reserve history | Opening + funding - paid = closing under recorded version semantics |
| SAV-009 | Variable bill cash reserve | Actual allocation/release records remain linked to real reserve account |
| SAV-010 | Allocation-only planner row | Preserved and flagged; not merged by name |

### H. Close history

| ID | Test | Expected result |
|---|---|---|
| CLS-001 | Monthly close event chain | Unique increasing sequence and valid previous-event links |
| CLS-002 | Reopened then reclosed month | Old snapshot preserved; new revision appended |
| CLS-003 | Missing prior event | Blocking diagnostic |
| CLS-004 | Latest monthly projection differs from latest event snapshot | Blocking diagnostic |
| CLS-005 | Unavailable budget snapshot | Preserved as unavailable; no reconstruction |
| CLS-006 | Account balance exception | Exact reason and undated activity count retained |
| CLS-007 | Year-end snapshot | Monthly coverage, account balances, outstanding items, and checklist preserved |
| CLS-008 | Snapshot edited after close | Detected as historical mutation; migration preserves original event payload |

## 4. Static source audit findings that affect validation

The source contains several migration-sensitive behaviours that must be reflected in the test harness:

- The startup loader accepts only schema version 2. A missing or unsupported version falls back to a fresh default state, and startup migrations then save that state. This is a critical preservation defect to address in a separate reviewed source change before any user-facing migration.
- The current backup validator is intentionally compatibility-tolerant: some missing or broken historical links are warnings, while duplicate primary IDs and malformed records are hard failures. The cloud validator must not simply copy those severity choices without domain-specific analysis.
- Some identifiers are timestamp-only, while others combine timestamp and random fragments or use deterministic recurrence root/slot IDs. New cloud identifiers need collision-safe generation; legacy IDs must remain stable.
- Some account balances are stored as decimal currency while reserve/settlement/close calculations also use integer cents. Conversion must be explicit by field.
- Several UI preferences are stored in localStorage keys outside the primary JSON state. The validator must classify them as preferences, not financial records.
- Household settlement modules are externally loaded from pinned commits. Their source must be included in the audit baseline/fingerprint so the validation contract cannot silently drift when those external assets change.

## 5. Acceptance criteria for a validator prototype

A read-only prototype is acceptable for review when it:

1. Reads a JSON file without modifying it.
2. Captures the exact input hash and schema version.
3. Enumerates every top-level collection and counts records.
4. Detects duplicate IDs for every collection that has an ID.
5. Validates references and reciprocal relationships across the defined graph.
6. Computes currency-aware totals and account roll-forward diagnostics.
7. Runs all applicable suites above and emits stable rule IDs.
8. Separates blocking errors, review warnings, and informational diagnostics.
9. Produces the same report for the same input and validator version.
10. Does not write to FinHub localStorage, cloud storage, or any account/transaction collection.

A validator is not migration-ready until it has been run against at least one current, one older, and one edge-case backup, with all findings reviewed and explained.

## 6. Evidence still needed

The audit can continue at source level without a personal backup, but it cannot honestly claim that actual user data conforms to the proposed dictionary.

The next useful input is a copied FinHub JSON backup. It may be anonymized, but IDs and relationships must remain intact. Without that input, the next phase can complete the static field inventory and test harness design, but cannot certify real-world data integrity or estimate the number of legacy exceptions.

## 7. Exit criteria before architecture selection

- All hard-failure rules have positive and negative test fixtures.
- Every warning category has a documented resolution or explicit acceptance policy.
- Current and older backups pass structural checks without source mutation.
- Transaction, account, debt, settlement, and savings monetary totals reconcile.
- Statement and Calendar relationship graphs validate.
- Close history snapshots and event chains remain byte-for-byte preserved.
- Validator output is deterministic and reviewable.
- No migration code writes to production or user data during validation.

**Phase 6 conclusion:** the validation contract is now testable on paper, but it has not been executed against a representative real export. Architecture selection and implementation remain gated on that evidence.
