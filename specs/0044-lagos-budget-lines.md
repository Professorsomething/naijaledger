# Spec 0044 — Lagos approved budgets and quarterly reports → budget_lines

- **Epic / Issue**: E4/E5 / issue to be opened with this spec (labels `needs-spec`, `needs-human`); state budgets are out of scope in spec 0037
- **Status**: Draft
- **Author**: agent (contributed on behalf of Isaac, outside contributor)
- **Needs human decision?**: **yes** — §7.1 (agency identity across states) and §7.2 (reuse terms). Label the issue `needs-human`.

## 1. Problem

`budget_lines` holds only federal rows (spec 0037). No state budget is loaded, so no view can answer
"what did a state budget for, and how much has it spent".

Lagos publishes the most structured state budget data we have found, as text PDFs (not scans) on
`lagosmepb.org` (Ministry of Economic Planning and Budget):

- Approved budgets, e.g. `Lagos-State-Y2025-Budget-NCOA-1.pdf`: rows by 12-digit administrative
  code with recurrent and capital columns.
- Quarterly Budget Implementation Reports (BIRs), 2023 to Q2 2026, e.g. `Y2026-LASG-Q2-BIR.pdf`
  (cover dated 2026-07-27, ~78 pages).

Derives from `SYSTEM_DESIGN.md` §4.5 and `data-model.md` (`budget_lines`).

### 1.1 What the 2026 Q2 BIR contains (read 2026-11-29, pages 1–17 verbatim)

Table 4, "Total Expenditure by Administrative Classification", columns:

| Code | Adminstrative Unit | 2026 Original Budget | 2026 Q2 Performance | 2026 Performance Year to Date (Q1-Q2) | % Performance Year to Date against 2026 Original Budget | Balance (against Original Budget) |
|---|---|---|---|---|---|---|

Sample rows (verbatim):

```text
011100100200 Office of The Deputy Governor 7,684,040,609.94 1,020,453,845.66 1,145,803,368.37 14.9% 6,538,237,241.57
014000100100 Office of the Auditor General State 4,083,608,647.73 774,409,119.53 1,530,584,007.12 37.5% 2,553,024,640.61
050000000000 SOCIAL SECTOR 132,686,033,788.85 13,652,660,167.30 26,760,910,020.85 20.2% 105,925,123,768.00
```

- Amounts are naira with two decimals; no unit in the header.
- Sector subtotal rows have codes ending in `0000000000` and upper-case names. The grand total row is "Total Expenditure".
- Table 9 (expenditure by economic code, p. 34) and Table 20 (capital expenditure by project, p. 58)
  could **not** be read by our tooling; their columns are unverified.

## 2. Scope & non-scope

- **In scope (v1)**
  - Lagos MEPB as a `catalog` source, with a new filename allowlist in link discovery (§3.1).
  - Adapter `lagos-mepb-bir`: **Table 4 only**, every BIR from 2023 Q1 to latest.
  - Adapter `lagos-mepb-approved`: the approved-budget administrative table.
  - Rows → `budget_lines` with `jurisdiction='state'`, `region='Lagos'` (matches the state-name form in `seeds/catalog.py`).
  - Check totals per document (§3.3).
- **Out of scope (each its own follow-up spec)**
  - Table 9 (economic code) and Table 20 (capital projects). Table 20 feeds constituency/LGA search later.
  - Revenue tables. Other states.
  - A `budget_underperformance` rule.
  - Public API for budget lines (already a follow-up in 0037).

## 3. Design

```text
lagosmepb.org catalog (archived) → allowlisted PDF children (archived, content-hashed)
  → adapter by filename pattern (bir | approved)
  → Docling tables (frozen grids in tests)
  → new mapper map_lagos_admin_table(grid) → list[row | rejected_row]
  → check totals (§3.3); fail closed per document
  → upsert_budget_line (state path, §4) + provenance edge with page number
```

### 3.1 Allowlist

Link discovery (`fetch/link_discovery.py`) has no filename allowlist today. Add an optional
per-source regex list; for Lagos MEPB:

```text
(?i)(BIR|BPR|BUDGET[-_ ]IMPLEMENTATION|BUDGET[-_ ]PERFORMANCE).*\.pdf$
(?i)Y?20\d\d.*(APPROVED|NCOA).*\.pdf$
```

Children not matching are recorded as discovered but not fetched. The same mechanism can serve #192.

### 3.2 Mapper

`budget_map.py`'s header lists do not match these headers, and `_parse_amount_cell` returns None
silently. Add a separate pure mapper:

- Anchored header match on `code`, `administrative unit` / `adminstrative unit`, `original budget`,
  `performance year to date`, and `q\d performance`.
- Fiscal year and quarter from the document title (`"2026 Q2"`, `"Q1-Q2"`); a title without both → document rejected.
- `parse_amount_strict(cell) -> int | Rejection`: `Decimal` → kobo half-up; anything not matching
  `^\d{1,3}(,\d{3})*(\.\d{2})?$` returns a rejection with the raw text. No guessing.
- Rows with codes ending in `0000000000` and the "Total Expenditure" row are kept as check totals, not lines.

### 3.3 Check totals (fail closed)

For each document: lines in each sector must sum to that sector subtotal, and all lines to
"Total Expenditure", exactly in kobo, for Original Budget and Year to Date. If any row is rejected
or any check fails, **nothing from that document loads**. The run reports the document id, page,
the rejected rows with raw text, and the size of each mismatch. A one-cell typo blocks a quarter
until a human fixes it; that is the intended trade-off for numbers we publish.

### 3.4 Quarters, amounts and precedence

The natural key is `(fiscal_year, agency_id, code, jurisdiction)`, but a BIR exists per quarter.

- Each quarter goes to `meta.quarters["Qn"] = {ytd, period_amount, document_id, page}` with a
  **nested** merge (`meta || jsonb_build_object('quarters', coalesce(meta->'quarters','{}') || :incoming)`),
  so loading Q1 after Q2 keeps both.
- Re-loading the same quarter replaces that quarter's entry, so revised reports land.
- `utilised_amount` is set **only from Q4** (full year). Until Q4 exists it stays null. Reason:
  `budget_payment_mismatch` compares `utilised_amount` with a full year of payments, and a year-to-date
  figure would raise false high-severity flags.
- `allocated_amount`: the approved budget wins. A BIR's "Original Budget" goes to
  `meta.bir_original_budget` and only fills `allocated_amount` when no approved-budget row exists. If they differ
  by more than 0.5%, set `meta.original_budget_mismatch = true` (data-quality signal, not a flag).

## 4. Data contracts / schemas

```python
NormalizedBudgetLine(
  ...,                                  # unchanged fields
  jurisdiction: str = "federal",        # "state" here
  region: str | None = None,            # NEW: "Lagos"
  meta: dict[str, object] | None = None,  # NEW (quarters, bir_original_budget)
  allocated_source: Literal["approved", "bir"] | None = None,  # NEW, for precedence
)
```

`upsert_budget_line` today inserts `region=NULL` and the JSON value `null` for `meta`, and only
updates `description` and `allocated_amount`. Add a state path: write `region`, apply §3.4 precedence
and nested `quarters` merge. With the new fields left at their defaults, federal behaviour is unchanged
(regression test).

## 5. Acceptance criteria (testable)

- [ ] A frozen Table 4 grid from the 2026 Q2 BIR maps the two MDA sample rows above; the SOCIAL SECTOR row is a check total, not a line.
- [ ] Check totals pass on the clean fixture. A fixture with one changed digit fails, and loads nothing from that document.
- [ ] A fixture with `"71,917.155.78"` in one row rejects the document and reports that row's raw text and page.
- [ ] Load Q2 then Q1: `meta.quarters` has both; `utilised_amount` is null.
- [ ] Load Q4: `utilised_amount` equals Q4 year to date.
- [ ] Re-load Q2 with a revised figure: `meta.quarters.Q2.ytd` takes the new value.
- [ ] Approved budget loaded after a BIR replaces `allocated_amount`; BIR loaded after approved does not, and sets `meta.bir_original_budget`.
- [ ] Loading the same document twice leaves row count and values unchanged.
- [ ] A filename not matching the allowlist is discovered but not fetched.
- [ ] Every row has a provenance edge with the PDF page.
- [ ] Existing spec 0037 federal tests pass unchanged.
- [ ] Manual run on all Lagos BIRs 2023 Q1 – 2026 Q2 recorded on the PR: rows per quarter, and pass/fail of the check totals per document.

## 6. Risks & mitigations

| Risk | Mitigation |
| --- | --- |
| Docling splits or merges columns on some quarters | Check totals fail closed; one frozen grid per layout year |
| Lagos changes layout between years | Header match, not column position |
| One typo blocks a quarter | Reported with page and raw text; follow-up for a reviewed correction record |
| Same MDA name in two states merges | §7.1 |

## 7. Open questions

### 7.1 Agency identity across states (needs decision)

`_upsert_agency` keys parties on name, and the natural key has no region. "Ministry of Health" in
Lagos and another state would become one party.

1. Namespace names (`Lagos State — Ministry of Health`). No migration, but budget agencies would
   stop matching the same agency in Lagos procurement rows (#192) unless party matching (spec 0014)
   links them.
2. Add `region` to `uq_budget_lines_natural` and to agency identity. A migration that touches federal rows
   (region null), but budget, procurement and payments for the same state agency stay one party.

Recommendation: option 2, because linking budget lines to contracts for the same agency is the point of loading both.

### 7.2 Reuse terms (needs decision)

The BIR states it "is published on the Lagos State Government website" and has no licence or reuse
notice in pages 1–17. Federal Budget Office PDFs have no record in `docs/licences/` today. Should Lagos
MEPB documents follow the Budget Office approach (public government publication, cite the source), or
need a signed record as in spec 0041?
