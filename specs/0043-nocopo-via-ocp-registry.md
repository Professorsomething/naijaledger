# Spec 0043 — Federal procurement (BPP / NOCOPO) via the OCP Data Registry

- **Epic / Issue**: E5 / issue to be opened with this spec (labels `needs-spec`, `needs-human`); alternative path while #173 is blocked
- **Status**: Draft
- **Author**: agent (contributed on behalf of Isaac, outside contributor)
- **Needs human decision?**: **yes** — the licence gate in §7.1. Label the issue `needs-human`.

## 1. Problem

Federal contracts are the largest procurement dataset in Nigeria, and none of it is loaded.
The NOCOPO host's certificate (`*.bpp.gov.ng`) expired on 2026-09-13
(`docs/learnings/2026-10-01-approved-source-bakeoff.md`), so #173 is blocked and the red-flag
rules in spec 0018 have no federal rows.

The Open Contracting Partnership (OCP) Data Registry keeps a monthly harvest of the same data as
[publication 64](https://data.open-contracting.org/en/publication/64). Spec 0041 loads seven state
publications from this registry and lists publication 64 as out of scope. This spec extends the
0041 loader to cover it.

What the registry page says (read 2026-11-28 and 2026-11-29):

| Field | Value |
| --- | --- |
| Title | Nigeria: Bureau of Public Procurement (BPP) |
| Retrieved from | `http://nocopo.bpp.gov.ng/OpenData.aspx` |
| Data date range | May 2021 – Oct 2026 |
| Last retrieved | Nov 19, 2026 (retrieved monthly) |
| Contracts / awards / tenders | 17,055 / 17,431 / 17,633 |
| Planning / parties / transactions | 98,866 / 114,477 / 13,629 |
| Tenderers, award items, documents | 0 each |
| Files | `full.jsonl.gz` (14 MB) and per-year `2021`–`2026.jsonl.gz` |
| Publisher's licence | link to `http://nocopo.bpp.gov.ng/license` (text not readable — see §7.1) |
| Registry footer | its CC BY 4.0 notice "does not apply to OCDS data, which is subject to the publishers' terms" |
| Quality notes | award dates from 1949-12-31 to 2919-11-25; no dates before 2021-05-01; 93 processes with an incorrect `ocid` prefix; repeated releases with no new detail |

## 2. Scope & non-scope

- **In scope**
  - Changes to the 0041 loader, listed in §3.1. State publications keep their current behaviour.
  - One seed row for publication 64 (`jurisdiction=federal`, `fetch_method=api`, `ingest_role=leaf`,
    `expected_cadence` null, as 0041 §3).
  - Date quarantine (§3.2) and `ocid` check (§3.3).
  - After load, run `production_rules()` and post flag counts per rule on the PR.
- **Out of scope**
  - The live NOCOPO crawl (#173). See §3.4 for how the two must converge.
  - Tenderer-level rules: the file has zero tenderer records.
  - The 13,629 transaction records (payments). Follow-up issue.
  - Any public surface (spec 0042 rules apply once data exists).

## 3. Design

```text
require licence record for publication 64 (§7.1 decides its form)
  missing → skip_reason=no_licence_record, no download
GET publication page; parse "Publisher's license" field + "Last retrieved"
download full.jsonl.gz (one file, as 0041)
archive bytes + fetch_record before parse
stream lines → prepare_release_dict → date quarantine → normalize_ocp_release
  → load_normalized_release(identity="ocp")
stamp tenders.meta: ocp_publication_id="64", ocp_retrieved_on, source_kind=ocp_registry, attribution
one summary line (state column "-")
```

### 3.1 Loader changes (`finance/ocp_registry.py`, `finance/ocp_load.py`)

| Today | Change |
| --- | --- |
| `OcpPublication.state_code: str` required | `state_code: str \| None`; `None` for federal |
| `stamp_normalized_release` always sets `tenders.state_code` | skip when `state_code is None` |
| `licence_record_path` → `ocp-state-{slug}.md` | federal record `ocp-federal-{slug}.md` (`slug="bpp"`); state path unchanged |
| `_gate_publication` refuses any non-PDDL signed phrase | unchanged unless §7.1 option 2 is chosen; then a per-publication allow flag, PDDL rule unchanged for states |
| `PUBLICATIONS` tuple has nine states | add `OcpPublication("bpp", "Federal", "64", None)` |
| summary prints `state` | prints `-` for federal; column kept so the format does not change |
| `MAX_COMPRESSED_BYTES` 50 MiB, decompressed 200 MiB | unchanged; full file is 14 MB compressed. If the decompressed size exceeds 200 MiB, raise the limit for this publication only and say so on the PR |

Per-year files are not used. One file keeps 0041's single-download path.

### 3.2 Date quarantine

A date is out of range if it is before 2000-01-01 or after `ocp_retrieved_on + 365 days`.
Applies to `awards[].date`, `contracts[].dateSigned`, `contracts[].date`, `tender.tenderPeriod.startDate`
and `tender.tenderPeriod.endDate`.

- Store the canonical date as null.
- Put the raw value on **that row's** `meta.raw_dates` (e.g. award `meta.raw_dates.date = "2919-11-25"`)
  and set `meta.date_quarantined = true`.
- Rule change in `anomaly/rules.py`: `repeat_winner` and `short_window` skip rows with
  `meta.date_quarantined = true`. Without this, `repeat_winner` would count undated awards as one
  window (`rules.py` treats an all-undated group as one window) and could add false flags.

### 3.3 `ocid` check

A malformed `ocid` is one that does not start with the publication's majority prefix (the most common
`ocds-xxxxxx-` value in the file, computed in a first pass over the stream). Load it under its raw
`ocid` and count it in `bad_ocid`. Do not rewrite it.

### 3.4 Converging with #173

When the NOCOPO certificate is renewed and #173 lands, the live loader must call
`load_normalized_release(identity="ocp")` and set `source_kind="live_portal"` (0041 §3.1).
The current NOCOPO seed uses the legacy identity; leaving it would double-count awards already loaded here.
Add this as an acceptance criterion on #173.

## 4. Data contracts / schemas

No migration. Field map: spec 0041 §4.3, except `tenders.state_code` stays null.
Summary line: 0041 format plus two columns:

```text
state publication_id retrieved_on releases awards_written awards_positive_amount skip_reason dates_quarantined bad_ocid
```

## 5. Acceptance criteria (testable)

- [ ] Missing `docs/licences/ocp-federal-bpp.md` → `skip_reason=no_licence_record`, downloader not called.
- [ ] A federal fixture loads with `tenders.state_code` null; state fixtures still get their state code.
- [ ] An award with date `2919-11-25` stores `awarded_at=null`, `meta.raw_dates.date="2919-11-25"`, `meta.date_quarantined=true`; summary `dates_quarantined=1`.
- [ ] `repeat_winner` on a fixture of 3 awards to one supplier, all date-quarantined, emits no flag.
- [ ] A fixture whose majority prefix is `ocds-abc123-` and one record `ocds-xyz999-…` loads that record once and reports `bad_ocid=1`; a second load does not duplicate it.
- [ ] Every loaded tender has `meta.ocp_publication_id="64"` and `meta.ocp_retrieved_on`.
- [ ] Loading the same file twice leaves tender, award and contract counts unchanged.
- [ ] All spec 0041 tests pass unchanged.
- [ ] Unit tests use fixtures only. One manual run against the live registry is recorded on the PR (rows loaded, quarantine counts, flag counts per rule).

## 6. Risks & mitigations

| Risk | Mitigation |
| --- | --- |
| Reusing data whose terms we have not read | §7.1 gate; fail closed until a human signs |
| Registry harvest lags the live portal | `ocp_retrieved_on` shown with every amount (spec 0042) |
| Bad dates create false flags | Quarantine + rule skip (§3.2) |
| Live and archive rows double-count later | §3.4 requirement on #173 |

## 7. Open questions

### 7.1 Licence gate (needs founder decision)

Spec 0041 loads only PDDL files. Publication 64 is not PDDL: the registry points to the publisher's
own licence page, which cannot be read because of the expired certificate. An Internet Archive copy
could not be fetched from our environment either.

1. **Wait.** Keep publication 64 refused until a person reads `nocopo.bpp.gov.ng/license`
   (browser warning click-through or a Wayback copy) and records the exact text.
2. **Allow a signed non-PDDL record for this one publication**, if the recorded terms permit reuse with
   attribution. Widens 0041's PDDL-only rule for one federal source.
3. **Ask BPP** for written reuse terms, in parallel with 1.

Recommendation: 1 and 3 together. The code and fixture tests can be written now; only the live load waits.
