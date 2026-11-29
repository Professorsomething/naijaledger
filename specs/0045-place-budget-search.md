# Spec 0045 — Search budget lines by LGA, federal constituency and senatorial district

- **Epic / Issue**: E10 / issue to be opened with this spec (labels `needs-spec`, `needs-human`); builds on #159 (ADM2 LGA gazetteer)
- **Status**: Draft
- **Author**: agent (contributed on behalf of Isaac, outside contributor)
- **Needs human decision?**: **yes** — §7.1 (reference-data licences), §7.2 (whether to run an LLM pass at all), §7.3 (publishing rule matches without per-row review). Label the issue `needs-human`.

## 1. Problem

A resident or a journalist cannot ask "what did government budget for my area?". Budget lines
(spec 0037, and Lagos in 0044) carry place names only inside free-text descriptions, and there is
no reference list of Nigerian places to match them against. Spec 0034 added free-text `lga` on
tenders and lists an ADM2 gazetteer as out of scope; #159 tracks it. There is also no public
budget-lines API yet (0037 defers it), so this spec adds a minimal one.

Federal constituency and zonal intervention projects show the problem. Examples from the federal
budget (via BudgIT's 2022 constituency projects report):

```text
ERGP202200371 ... IN EBONYI NORTH SENATORIAL DISTRICT
... IN IDANRE LGA IN ONDO CENTRAL SENATORIAL DISTRICT, ONDO STATE
ZIP20221353 - PROVISION OF EQUIPMENT FOR ARTISANS TO ENHANCE PRODUCTIVITY - 180,000,000
```

BudgIT reports that about one in two of these lines names no place at all. That absence is itself
useful public information, and the search must show it honestly rather than hide it.

## 2. Scope & non-scope

- **In scope**
  - A gazetteer: 36 states + FCT (existing `nigeria_states.json`), 774 LGAs, 360 federal constituencies,
    109 senatorial districts, and which LGAs make up each constituency and district. Closes #159's LGA part.
  - A rule-based location extractor over `budget_lines.description`, writing to a new
    `budget_line_locations` table. One line can have several locations.
  - Public API: place lookup and budget lines by place.
  - A web page per place listing its budget lines, with a count of lines in the same state and year
    that name no place.
- **Out of scope**
  - Ward level (level 3). Boundaries polygons and map shading (follow-up; points are enough for v1).
  - Tender and award locations (0034 already holds free-text LGA on tenders; joining them is a follow-up).
  - State House of Assembly constituencies.
  - Any anomaly flag. "Names no place" is shown as a count, not a flag, because it is the budget's
    format, not evidence of wrongdoing.

## 3. Design

```text
reference files (§7.1) → seed loader → geo_lgas, geo_constituencies, geo_constituency_lgas
budget_lines.description
  → normalize (upper, collapse spaces, strip punctuation except '/', '-')
  → rule extractor (§3.2) → budget_line_locations (method='rule')
  → [optional, §7.2] LLM proposer → budget_line_locations (method='llm', status='proposed')
GET /v1/places?q=                → place autocomplete
GET /v1/places/{id}/budget-lines → lines located at the place or inside it (§3.3)
web: /places/:id
```

### 3.1 Gazetteer

- **LGAs:** 774 rows with `state_code`, `name`, `pcode` (OCHA P-code if §7.1 allows that source),
  and `aliases` (spelling variants, e.g. `IFAKO-IJAIYE` / `IFAKO IJAYE`).
- **Constituencies and districts:** from INEC's published lists (§7.1). Each has `kind`
  (`federal_constituency` | `senatorial_district`), `name`, `state_code`, INEC code where printed
  (e.g. `SD/001/AB`), and member LGAs. Example rows from INEC's 2015 information kit:
  `Abia North SD/001/AB Umunneochi/ Isuikwuato/ Ohafia/ Arochukwu/Bende` and
  `Aba North/Aba South`.
- **Validation at seed time** (fail closed): counts are 774 / 360 / 109; every LGA belongs to exactly
  one senatorial district; every LGA belongs to at least one federal constituency; every member LGA
  name resolves to a `geo_lgas` row in the same state. A failed check loads nothing and prints the bad rows.

### 3.2 Rule extractor

Pure function `extract_locations(description, gazetteer) -> list[LocationMatch]`.

1. **Explicit patterns first**, longest match wins:
   `<NAME> (FEDERAL CONSTITUENCY|FED. CONST.)`, `<NAME> SENATORIAL DISTRICT`,
   `<NAME> (LGA|L.G.A|LOCAL GOVERNMENT( AREA)?)`, `<NAME> STATE`.
2. **Bare names** second: whole-word match of LGA names and aliases, only when the line also names
   the state, or the name is unique across all states.
3. **Ambiguity:** an LGA name used in more than one state (e.g. `SURULERE`, `OBI`, `IREPODUN`)
   without a state in the text is stored as `status='ambiguous'` with all candidates, and is not
   shown on any place page.
4. **Roll-up:** a match at LGA level also implies its constituency and district; that is derived at
   query time, not stored.
5. Every match stores `matched_text` and character offsets into the **raw** description (the normaliser
   keeps an offset map back to the raw string), so a reader can see exactly why a line was placed.
6. An ambiguous name writes one row per candidate, sharing a `match_group` id.

**State of a budget line.** `budget_lines.region` holds a state *name* (`'Lagos'`, spec 0044) and is
null for federal lines. Map it to a code with `build_state_name_to_code()` (`geo_data.py`). A federal
line has a state only through a location match.

**Provenance.** Each location row gets a `provenance_edge` with `subject_type='budget_line_location'`,
pointing at the same document and page as the budget line's own edge, with `method='rule'` (or `llm`)
and `method_version`. Gazetteer reference files are fetched and archived through the normal
fetch/archive path, and every `geo_*` row stores the `source_document_id` it came from.

### 3.3 Query semantics

For a place P, return lines whose location is P, or an LGA inside P. A line located only at a
higher level (state, or a senatorial district containing P) is listed in a separate
"covers a wider area" group, never mixed into P's total. A line with several matches inside P
(e.g. an LGA and its district) counts once (`DISTINCT budget_line_id`).

Next to each total, show the **unlocated count**: budget lines with the same `fiscal_year` and
`jurisdiction` (and, for state lines, the same `region`) that have no accepted location. For a federal
place that is the national federal count for that year.

## 4. Data contracts / schemas

Migration `0014_place_gazetteer` (next after `20260714_0013`). Downgrade drops only the new tables.

```sql
CREATE TABLE geo_lgas (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  state_code text NOT NULL, name text NOT NULL, pcode text NULL,
  aliases text[] NOT NULL DEFAULT '{}',
  source_document_id uuid NOT NULL REFERENCES documents(id),
  UNIQUE (state_code, name)
);
CREATE TABLE geo_constituencies (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  kind text NOT NULL CHECK (kind IN ('federal_constituency','senatorial_district')),
  state_code text NOT NULL, name text NOT NULL, inec_code text NULL,
  source_document_id uuid NOT NULL REFERENCES documents(id),
  UNIQUE (kind, state_code, name)
);
CREATE TABLE geo_constituency_lgas (
  constituency_id uuid REFERENCES geo_constituencies(id),
  lga_id uuid REFERENCES geo_lgas(id),
  PRIMARY KEY (constituency_id, lga_id)
);
CREATE TABLE budget_line_locations (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  budget_line_id uuid NOT NULL REFERENCES budget_lines(id) ON DELETE CASCADE,
  level text NOT NULL CHECK (level IN ('state','senatorial_district','federal_constituency','lga')),
  lga_id uuid NULL REFERENCES geo_lgas(id),
  constituency_id uuid NULL REFERENCES geo_constituencies(id),
  state_code text NOT NULL,
  match_group uuid NOT NULL,   -- shared by the candidates of one ambiguous match
  method text NOT NULL CHECK (method IN ('rule','llm','manual')),
  status text NOT NULL CHECK (status IN ('accepted','proposed','ambiguous','rejected')),
  matched_text text NOT NULL, span_start int NOT NULL, span_end int NOT NULL,  -- raw description
  method_version text NOT NULL,
  created_at timestamptz NOT NULL DEFAULT now(),
  CHECK ((level = 'lga' AND lga_id IS NOT NULL AND constituency_id IS NULL)
      OR (level IN ('senatorial_district','federal_constituency') AND constituency_id IS NOT NULL AND lga_id IS NULL)
      OR (level = 'state' AND lga_id IS NULL AND constituency_id IS NULL)),
  UNIQUE NULLS NOT DISTINCT (budget_line_id, method, method_version, level, lga_id, constituency_id, state_code, span_start)
);
```

Status and review:
- `method='rule'` rows are `accepted` (subject to §7.3).
- `method='llm'` rows are `proposed`. They go through spec 0022 with `subject_type='budget_line_location'`.
  Add a side effect in `review/service.py` (as stories have today): `approve_publish` sets the row to
  `accepted`, `reject` sets it to `rejected`.
- Re-running the extractor with a new `method_version` replaces that method's rows for the line.
  `manual` rows are never touched.

API (additive, versioned per spec 0024, using the existing `Page{items, limit, offset, count}` shape):

```text
GET /v1/places?q=idanre&kind=lga&limit=&offset=      → Page[PublicPlace{id, kind, name, state_code, parent_ids}]
GET /v1/places/{id}/budget-lines?year=&group=&limit=&offset=
                                                     → Page[PublicPlaceBudgetLine{budget_line: PublicBudgetLine,
                                                         group: 'in_place'|'wider_area', location, matched_text}]
GET /v1/places/{id}/summary?year=                    → {place, total_in_place_by_year, unlocated_count}
PublicBudgetLine = {id, fiscal_year, agency, code, description, allocated_amount, jurisdiction, region, source_document_id, page}
```

## 5. Acceptance criteria (testable)

- [ ] Seed validation passes on the reference files and fails (loads nothing) on a fixture with an LGA in two senatorial districts.
- [ ] `"... IN IDANRE LGA IN ONDO CENTRAL SENATORIAL DISTRICT, ONDO STATE"` yields an accepted LGA match `IDANRE` (ON) and a senatorial-district match `ONDO CENTRAL`, with correct spans.
- [ ] `"... IN EBONYI NORTH SENATORIAL DISTRICT"` yields one senatorial-district match and no LGA.
- [ ] `"CONSTRUCTION OF ROAD IN SURULERE"` with no state yields `status='ambiguous'` with two candidates (Lagos, Oyo) and appears on neither place page.
- [ ] `"PROVISION OF EQUIPMENT FOR ARTISANS TO ENHANCE PRODUCTIVITY"` yields no location and is counted in `unlocated_count_same_state_year`.
- [ ] `/v1/places/{Idanre}/budget-lines` returns the Idanre line; the Ondo Central page lists it inside its total; an `ONDO STATE`-only line appears under `wider_area` on both, not in either total.
- [ ] Re-running the extractor with the same `method_version` creates no duplicate rows; a `manual` row survives a re-run.
- [ ] Measured on the PR, not in CI: on the loaded 2025 federal constituency lines, the share located by rules, the share ambiguous, and the share unlocated. Precision of rule matches on a random sample of 200, labelled by a person (not the model that wrote the extractor): target ≥ 95%.
- [ ] The Ondo Central summary counts the Idanre line once even though it has an LGA match and a district match.
- [ ] Every location row has a `provenance_edge` with `subject_type='budget_line_location'`; every `geo_*` row has a `source_document_id`.
- [ ] `approve_publish` on an `llm` location sets it `accepted`; `reject` sets it `rejected`.
- [ ] For these 10 places, the page lists the same lines as a manual text search of the source PDF:
  Idanre, Ikorodu, Badagry, Bende, Kano Municipal (LGAs); Aba North/Aba South (federal constituency);
  Ondo Central, Ebonyi North, Abia North (senatorial districts); Surulere (must show nothing until a state is named).

## 6. Risks & mitigations

| Risk | Mitigation |
| --- | --- |
| Wrong place shown for a project | Spans and matched text shown on every row; ambiguous names held back; precision measured by a person |
| Constituency lists out of date | Record the source document and date on the seed; validation counts fail closed if numbers change |
| LLM invents locations | Off by default (§7.2); if on, proposals are hidden until a human accepts them |
| "No place named" read as an accusation | Shown as a neutral count with the reason ("the budget line names no location") |

## 7. Open questions

### 7.1 Reference-data licences (needs decision)

| Data | Candidate source | Format | Licence status |
| --- | --- | --- | --- |
| 774 LGAs + P-codes | OCHA COD-AB Nigeria on HDX (`cod-ab-nga`, OSGOF/OCHA, admin levels 0–3) | XLSX / shapefile | Not confirmed from the page; HDX CODs are commonly CC BY-IGO — must be read and recorded |
| 774 LGAs (fallback) | `xosasx/nigerian-local-government-areas` (Wikidata-based, points) | CSV / JSON | MIT |
| Constituencies + districts with member LGAs | INEC 2015 General Elections information kit (text PDF, per state) | PDF tables | "© INEC. All Rights Reserved" on the INEC site; public government publication |
| Constituency boundaries | Stears (GRID3 + INEC) | — | "non-commercial usage only"; not used in v1 |

Questions: may we republish INEC's constituency-to-LGA lists as derived reference data with
attribution? Is the 2015 kit complete for all 36 states and the FCT (a partial read suggests yes;
must be checked page by page)? The constituency map is believed unchanged since 1996, which also needs a check.

### 7.2 LLM pass (needs decision)

Rules alone will miss phrasing like "AT OKE-ODO COMMUNITY" (a community, not an LGA). An LLM can
propose an LGA for those, but every proposal needs human review, and the project's principle is that
AI proposes and humans decide. Recommendation: ship v1 rules-only, measure the unlocated share, and
decide on an LLM pass from that number.

### 7.3 Publishing rule matches without review (needs decision)

AGENTS.md prime directive 3 requires human review for published claims. A rule match ("this budget
line names Idanre LGA") is a deterministic reading of the government's own text, shown with the
matched words, not a claim of wrongdoing. Recommendation: rule matches are published without
per-row review, and the precision sample in §5 is the human check for each `method_version`.
The founder should confirm that reading of directive 3.
