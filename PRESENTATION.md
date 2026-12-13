# TruthLayer AI: full presentation brief

Everything about the project in one file: what it is, why, how it works, what we built, what worked, what did not, the honest numbers, a demo script, slide outline, likely questions, and a pre-presentation checklist.

- **Repository:** https://github.com/aayushnamdev/truthlayer-ai (branch `main` is the finished product)
- **Merged pull request:** https://github.com/aayushnamdev/truthlayer-ai/pull/1
- **Where the numbers come from:** `reports/results.md` (first score), `reports/results-v2.md`, `reports/results-v3.md`
- **No API key or secret is in this file or in the repository.**

---

## 1. One-minute pitch

**TruthLayer AI checks whether API documentation is still true after the API changes, fixes only the parts that broke, and republishes a verified copy that people and AI assistants can trust.**

The problem in three sentences: when an API moves to a new version, the old documentation keeps saying things that are no longer true. Nobody notices until a developer's code breaks. TruthLayer compares the old docs with the new API definitions, lists every claim that went stale, and proposes small, reviewable fixes that a person approves.

**In one line for a friend:** "It is a spell-checker for out-of-date software documentation: it spots what is no longer true, proposes small fixes, and a human signs off."

---

## 2. The real test case

- **API:** CMS **Blue Button 2.0** (the US Medicare claims-data API).
- **Change:** v1 (**FHIR STU3**) to v2 (**FHIR R4**). V2 is not backward compatible with v1.
- **The "booklet" being checked:** CMS's old v1 documentation. CMS removed it from its website. We recovered it from CMS's own public GitHub history.
- **The "answer key":** 35 v1-to-v2 changes that CMS explicitly states in its own public material.
- **Resources covered:** Patient, Coverage, ExplanationOfBenefit (EOB). These are the three resources the Blue Button API exposes.

Why this case: real data, real government API, a real documented migration, and a public list of changes to grade the tool against.

---

## 3. How it works (simple version)

Think of a teacher marking homework against an answer sheet.

1. **Read the answer sheet.** The official machine-readable description of the API (which fields exist, which are required, what they are called) for both versions.
2. **Read the doc.** Split it into sections, paragraphs, table rows and code or JSON samples. Note every place it names a field or makes a claim.
3. **Compare.** Plain, repeatable code (no AI) checks each mention: does it still exist, was it renamed, is it now required, did its rules change? Each problem gets a **label** and a **severity**.
4. **Suggest small fixes.** Only for serious findings, an AI (Claude) proposes a tiny correction. A person approves or rejects. Nothing is published without approval.
5. **Publish.** Verified pages, `llms.txt` and `llms-full.txt` (AI-readable), a Word export, and an MCP server so Claude can search the verified docs. Every step is written to an audit log.

**Key design rule:** detection is deterministic code. **AI is used only to write fixes**, never to decide what is wrong.

### Architecture

```mermaid
flowchart LR
  A[v1 + v2 FHIR definitions<br/>capability statements<br/>CARIN / Blue Button profiles<br/>HL7 R3-R4 maps] --> B[Spec diff<br/>added, removed, changed,<br/>renamed, rule changes]
  D[Old docs<br/>Markdown + samples] --> E[Docs map<br/>located passages and<br/>context-checked mentions]
  B --> F[Drift classifier<br/>WRONG, NEEDS_NOTE, GHOST,<br/>EXAMPLE, MISSING, UNVERIFIABLE<br/>+ severity]
  E --> F
  F --> G[Reports<br/>Fix these first]
  F --> H[AI fixer<br/>only CRITICAL and HIGH<br/>hard cost limit]
  H --> I{Human or<br/>auto-HIGH approval}
  I -->|APPROVED only| J[Publish<br/>pages, llms.txt, Word, samples]
  J --> K[MCP server for Claude]
  F -.-> L[(Audit log)]
  H -.-> L
  I -.-> L
```

### Package modules (`truthlayer/`)
| Module | Job |
|---|---|
| `fhir_adapter` | Reads FHIR StructureDefinitions, capability statements, profiles |
| `maps` | Parses HL7's official R3-to-R4 version maps (confirmed renames) |
| `specdiff` | ADDED / REMOVED / CHANGED / RENAMED / POSSIBLE_RENAME, search-parameter differences, rule changes |
| `docmap` | Parses the booklet and links mentions to elements, only when context fits |
| `claims` | Word check: does the passage actually state something false? (WRONG vs NEEDS_NOTE) |
| `unverifiable` | Finds header and policy statements no spec can prove |
| `drift` | Labels, severities, "Fix these first" report |
| `style` | Client style-rule engine |
| `fixer`, `sample_edit` | AI fixer (prose rewrite; JSON samples use small checked edits) |
| `budget`, `settings` | Hard cost limit ledger; `truthlayer.yml` settings |
| `approval`, `publisher`, `mcp_server`, `audit` | Approve, publish, serve to Claude, log everything |
| `dashboard`, `dashboard_data` | Streamlit web dashboard |
| `cli`, `pipeline`, `score`, `logging_setup` | Commands and glue |

---

## 4. What the findings mean

**Labels**
| Label | Meaning |
|---|---|
| WRONG | The text **states something now false** (for example a renamed field name) |
| NEEDS_NOTE | The text only **names** a field whose rules changed and says nothing false. A writer should add the new rule |
| GHOST | The doc describes something that is **gone** in v2 (for example the `ReferralRequest` resource) |
| EXAMPLE | Only a **sample** shows the old shape |
| MISSING | v2 adds or changes something and the doc is silent |
| UNVERIFIABLE | Header or policy claims no spec can prove; a human must check |

**Severity:** CRITICAL (removed, renamed or now-required items named in the text, ghost resources), HIGH (wrong examples, rule changes in text), MEDIUM (missing required items), LOW (optional additions, listed in an appendix).

**Confidence:** HIGH, or LOW with "ask a human" (guessed renames always get this).

**What gets compared:** type, cardinality, value-set bindings and strength, fixed/default values, reference target types, slicing, must-support, required slices (from CARIN BB and CMS Blue Button profiles), search parameters, resources, interactions.

---

## 5. Timeline: what we did, phase by phase

### Phase 1: Gather the truth (branch `phase-1`)
- Created `CLAUDE.md` with the rules: use only public CMS material, never invent data, list every saved file in `truth/SOURCES.md` (URL, date, SHA256), mark anything we write ourselves as SYNTHETIC.
- Downloaded the v1 and v2 **capability statements** from the CMS sandbox (both valid JSON: FHIR 3.0.2 and 4.0.1; both list Patient, Coverage, ExplanationOfBenefit).
- Saved the live CMS documentation pages as Markdown (`docs/v2/`).
- Built the **ground truth**: `truth/v1-v2-changes.csv`, **35 changes** CMS explicitly states, from the BCDA v1-vs-v2 page, BFD v2 RFCs (Patient, Coverage) and the BFD wiki. Breakdown: 18 changed, 9 added, 5 renamed, 3 removed.
- Wrote 11 **SYNTHETIC** client style rules (`rules/healthplan-style.yml`).
- Wrote `truth/PHASE1-REPORT.md`.

### Phase 1b: Recover the removed v1 docs
- `bluebutton.cms.gov/v1/` returns 404. The Internet Archive fetch was blocked.
- Found the old site source in CMS's own repo **`CMSgov/bluebutton-site-static`**. The v1 page was unpublished on 2025-08-08 (commit `eeb860d1`) and deleted on 2025-10-06 (commit `f474e7c6`).
- Took the snapshot at commit `f9391f119db329a9d308da8652e7be8a8c4a842a` (2023-12-26, when v1 and v2 were both live). Converted `_pages/v1.md` and `_pages/eob.md` to clean Markdown, plus the STU3 sample files.
- Fixed a wrong sentence in the report about BCDA (BCDA is a separate CMS API that shares the underlying BFD data).

### Phases 3 to 5: Build, run and score (branch `phase-3-5`)
- Built the Python package and CLI: spec adapter, spec diff, docs map, drift classifier, style checker, AI fixer (with a labelled MOCK mode), approval flow, publisher, MCP server, audit log, tests, README.
- Rule: the answer key was **not read while building or tuning**. Scored **once**, reported unchanged: `reports/results.md`.

### Improvement round (branch `v1-production`)
- Severity levels, rule and profile comparison, HL7 official renames, context-aware matching, UNVERIFIABLE label, budgeted AI fixer, dashboard, CI, GitHub Action, Docker, Makefile, `truthlayer.yml`, pinned dependencies. Second score: `reports/results-v2.md`.
- Ran the **real AI fixer** (after the user supplied a key).

### Third round (branch `v1-production-v3`)
- Added the **NEEDS_NOTE** label so that WRONG means the text really states something false. Third score: `reports/results-v3.md`.
- Retried unusable AI answers with a shorter-reply prompt.
- Dashboard `--host` option for phone access.

### Go-live work
- JSON sample fixes changed to **small checked edits** (`old_text`, `new_text`, a reason of 20 words or fewer), validated as JSON; approved sample fixes are publishable (fenced samples keep their fences; JSON files go to `publish/samples/`).
- Dashboard opens on a **saved real run** (read-only, no AI), optional password gate, "About this demo" panel, phone layout, `streamlit_app.py`, pinned `requirements.txt`, theme.
- Opened and **merged pull request #1** into `main`.
- Fixed `requirements.txt` after a Streamlit Cloud deploy failure (`pillow==13.0.0.post1` is not on PyPI; changed to `pillow==13.0.0`, `certifi>=2026.10.18`; verified all 53 pins install in a fresh Python 3.12 virtual environment from pypi.org).

---

## 6. The scores (all three, side by side)

Scored against CMS's 35 listed changes. "Caught" means at least one finding names that element (a loose resource-plus-element-name match).

| Measure | First (blind) | Second | Third |
|---|---|---|---|
| CMS changes caught | 21 of 35 (60%) | **32 of 35 (91%)** | 32 of 35 (91%) |
| Missed completely | 12 | 1 | 1 (`IncludeIdentifiers` header) |
| In the difference list but no finding | 2 | 2 | 2 |
| Findings in total | 65 | 155 | 155 |
| WRONG (text states something false) | 8 | 20 | **3** |
| NEEDS_NOTE | n/a | n/a | **17** |
| GHOST | 1 | 1 | 1 |
| EXAMPLE | 5 | 12 | 12 |
| MISSING | 51 | 112 | 112 |
| UNVERIFIABLE | n/a | 10 | 10 |
| Severity (critical / high / medium / low) | n/a | 9 / 22 / 39 / 85 | **4 / 11 / 45 / 95** |
| Precision of CRITICAL + HIGH findings | n/a | 42% (13 of 31) | **67% (10 of 15)** |
| Strict precision, all findings | 43% (28 of 65) | 28% (43 of 155) | 28% (43 of 155) |
| Run time (whole pipeline) | 0.34 s | 0.63 s | about 0.6 s |

### How to read these honestly (important)
- **Only the first score is blind.** The second and third were taken **after** I had seen CMS's list and what the first run missed. They show known gaps being closed, **not** an independent test.
- **Disclosure about the first score too:** I wrote the answer-key file in an earlier turn of the same conversation, so its contents were in my context. I never opened it during the build and put no element names from it in the code, but I cannot prove it had no influence. Describe it as "built blind to the file", not "never seen".
- **Strict precision is low on purpose-of-design:** many findings are real v1-to-v2 differences in the official definitions that CMS simply did not list (CMS says "approximately 35" EOB elements were added and names only a few). I read all 39 critical, high and medium findings that are not on CMS's list: none was a wrong match. The remaining low ones were not read one by one.
- **"Caught" is loose:** it can credit a finding that says something different about the same element.
- **Third score, same recall:** the change from second to third was about the **names** of findings (WRONG split into WRONG and NEEDS_NOTE), not about finding more.

### What the first-round misses were, and why
Value-set and default changes (tool only compared type and cardinality), slicing and identifier rules (profile rules), the `IncludeIdentifiers` header (in no machine-readable file), an `EOB.referral` target-type change, and the children of a brand-new parent element (`Coverage.class.*`, folded under their parent). The improvement round addressed these.

### Still missed
The `IncludeIdentifiers` header: the booklet never mentions it, so there is nothing to compare. Also, `Eob.hospitalization` and `Patient.animal` were removed and the booklet is silent, so there is no text to fix.

---

## 7. Strong example findings (good for slides)

1. **Renamed field (WRONG, CRITICAL).** EOB page line 108 lists `careTeamLinkId`. In v2 it is `careTeamSequence`. Confirmed by HL7's official R3-to-R4 map. Same for `diagnosisLinkId` to `diagnosisSequence`, and `item.service` to `productOrService`.
2. **Resource that no longer exists (GHOST, CRITICAL).** The booklet says an entry can contain a `ReferralRequest`. FHIR R4 has no such resource.
3. **Old sample (EXAMPLE, HIGH).** The Coverage sample shows a `grouping` block (`subGroup`, `subPlan`). v2 has no `grouping`; it uses `class`.
4. **Now required (NEEDS_NOTE).** The booklet lists `status`, `type`, `patient`, `insurance` as plain field names. In v2 they are required. No wording is false, but a writer should add the new rule.
5. **Real AI fix.** A JSON sample showed `"patient": "123456789"`. v2 makes `patient` a Reference. The AI proposed `"patient": {"reference": "Patient/123456789"}` (valid JSON, auto-approved, published with code fences intact).

---

## 8. The real AI run

- **Model:** `claude-haiku-5-5` only.
- **Rules enforced in code:** hard cost limit, call cap, only CRITICAL and HIGH findings, 400 output tokens, retries counted against the budget, key scrubbed from all output, the AI runs only with `--live` or a dashboard button.
- **Total:** **37 real calls, about $0.07** at assumed prices (the prices in `truthlayer.yml` are my assumptions, not looked up; the budget check doubles them for safety). Total tokens: about 15,063 in and 11,268 out. Check the Anthropic console for the true bill.
- **Run history:**
  - Test call: 283 in, 212 out, about $0.0013.
  - Main run: 24 more calls (25 total), 8,644 in, 6,813 out, about $0.044 (stopped at the 25-call cap).
  - Retry of 7 unreadable replies: 7 calls, about $0.016. Result: 1 fixed, 1 correctly unchanged, 5 unusable.
  - Sample-edit retry: 5 calls, about $0.012. Result: 1 fixed (the `patient` Reference above), 1 correctly unchanged, 3 still unusable.
- **Insight worth saying out loud:** the model correctly **declined most passages** ("the passage is only a field name, nothing in it is wrong"). That is what led to the NEEDS_NOTE label: many findings are real spec changes where the old text never made a claim that is now false.

---

## 9. The product pieces

- **CLI** (`truthlayer`):
  `check [--fail-on S]`, `style`, `fix [--live] [--retry-unparseable] [--overwrite]`, `ai-test`, `review`, `approve [ID | --auto-approve-high]`, `reject ID`, `publish`, `run [--live]`, `app [--host]`, `demo`, `serve-mcp`, `score CSV`.
- **Dashboard** (Streamlit): opens on a **saved real run** (read-only, no AI, cannot spend money). Pages: Home (with "About this demo"), Overview (score cards, three-score table), Fix these first (filters), Finding detail (old text next to v2 truth, highlighted differences, the AI fix), Downloads (verified Markdown zip, `llms.txt`, Word file, audit log), Audit log. "Ask AI for a fix" shows only in work mode **and** with a key. Optional `APP_PASSWORD` secret. Phone-friendly top navigation.
- **MCP server:** tools `search_docs`, `get_page`, `get_drift_report`, `get_change`; serves only `publish/` and `reports/`.
- **GitHub Action** (`truthlayer-check.yml`): runs in MOCK mode (no key) when `data/` or `docs/` change; uploads the report; writes a job summary; fails on CRITICAL for pull requests and manual runs, only reports on plain pushes.
- **CI** (`ci.yml`): pytest, ruff, mypy on Python 3.11 and 3.12, no AI calls.
- **Packaging:** `pyproject.toml` with pinned dependencies, `truthlayer.yml` (paths, model, limits, thresholds, prices), Dockerfile, `.env.example`, Makefile, `requirements.txt`, `streamlit_app.py`, `.streamlit/config.toml`.

### Run it
```bash
git clone https://github.com/aayushnamdev/truthlayer-ai && cd truthlayer-ai
make install          # pip install -e ".[dev]"
make run              # check + fix (MOCK mode) + publish on the Blue Button case
make app              # dashboard at http://localhost:8501
make demo             # same on SYNTHETIC test data
make test             # pytest + ruff + mypy
```
Real AI (optional): put `ANTHROPIC_API_KEY` in your **environment** or a local `.env` (git-ignored), then `truthlayer ai-test` (one call) and `truthlayer fix --live`.

### Live demo on Streamlit Community Cloud (settings)
- Repository: `aayushnamdev/truthlayer-ai`
- Branch: `main`
- Main file path: `streamlit_app.py`
- Advanced settings: Python **3.12**
- Secrets: none required. Optional `APP_PASSWORD = "your-password"`. **Do not add an API key** to the public app.

---

## 10. Quality and checks

- **116 tests** pass; ruff and mypy pass. Tests never call the real API (a fake client is used). Planted cases cover value-set changes, renames (official and guessed), context traps, unverifiable statements, severity, budget limits, retries, key scrubbing, sample edits, the dashboard (including: no AI on page load, no AI button without a key, password gate).
- **CI on GitHub:** passed on Python 3.11 and 3.12 in every real run. The drift-check Action ran for real; its final severity gate fails on pull requests **by design** (the real booklet has critical findings).
- **Dashboard:** every page opened at phone (390 px) and desktop (1280 px) size with a headless browser: no errors, no sideways scrolling.
- **Requirements:** all 53 pinned packages install into a fresh Python 3.12 virtual environment from pypi.org.

---

## 11. What worked

- Recovering the removed v1 docs from CMS's own GitHub history.
- Using HL7's **official** R3-to-R4 maps to confirm renames (7 confirmed) instead of guessing.
- Separating base-spec differences from profile-only differences.
- Context-aware matching removed the first run's false alarms (a bare word like "Coverage" no longer matches `ExplanationOfBenefit.insurance.coverage`).
- Splitting WRONG from NEEDS_NOTE made the "Fix these first" list shorter and truer (CRITICAL and HIGH precision 42% to 67%).
- The budget guard rails: real AI use stayed at about $0.07 with a hard $1 limit.
- The read-only "saved real run" dashboard, which can be public safely.
- CI, the GitHub Action, and the audit log.

## 12. What did not work, went wrong, or is unfinished (be upfront about these)

- **Postman collection:** returned 404 on both CMS hosts; not collected.
- **`bluebutton.cms.gov/v1/`:** 404 (removed). Internet Archive fetch was blocked by the tool, so the docs came from GitHub history instead.
- **GitHub wiki web pages:** not reachable in the build environment; read from the wiki's git repository.
- **The API key was not in the environment** several times even though the task said it was. A platform rule also blocks saving a key for Anthropic's own host. Real AI runs happened only after the user supplied a key. (The user pasted the key into chat several times; it should be treated as exposed and revoked. It was never saved to a file or committed.)
- **MCP SDK v2** renamed the server class (`FastMCP` to `MCPServer`); code was adapted.
- **First draft of the HL7 map parser** mixed the R3-to-R4 and R4-to-R3 directions and lost parent paths; fixed.
- **First-round false alarm** from matching a bare "Coverage"; fixed with context-aware matching.
- **Accidental overwrite:** I once ran the full pipeline, which re-ran the fixer in MOCK mode and overwrote the real AI proposals. I restored them from git and added a guard: a MOCK run now refuses to overwrite real AI proposals unless `--overwrite` is passed.
- **AI answers that could not be read:** some replies were cut off at the 400-token limit. A shorter-reason prompt and a small-edit format for JSON samples fixed some; **3 sample fixes (P-008, P-010, P-017) are still unusable**.
- **Precision against CMS's list is low (28% overall)** because the tool reports many real differences CMS did not list, and 112 findings are MISSING (mostly low-value optional additions, about 6 are only a must-support flag).
- **Scoring is loose** ("caught" = same resource plus element name).
- **Not blind after round one** (see section 6).
- **Dockerfile never built** (no Docker engine was running in the build session).
- **Streamlit Cloud:** the first deploy failed on a bad pin (fixed). Whether the live app is up is something to **verify before presenting**.
- **The AI fixer's price figures are assumptions**, not looked up.
- **`publish/samples/` is empty on the real run** because no sample-file fix was approved there (the code path is tested on fixtures).
- **Tool limits:** it only understands FHIR StructureDefinitions and Markdown docs (OpenAPI and other formats would need new code); it compares docs with the **specification**, not with the **live API**.
- **It is a prototype.** It has not been used by a real documentation team.

---

## 13. Honest claims: say this, not that

| Say | Do not say |
|---|---|
| "Caught 32 of the 35 changes CMS lists" **plus** "only the first score, 21 of 35, was blind" | "32 of 35 on a blind test" |
| "Detection is deterministic code; AI only writes the fixes" | "AI finds the errors" |
| "Real AI cost was about 7 cents over 37 calls" | "AI is free" or an exact bill (prices were assumed) |
| "It compares docs against the API specification" | "It tests the live API" |
| "A human approves every fix" (auto-approve exists only for high-confidence changes and is logged as `auto`) | "Fully automatic" |
| "Prototype on one real case" | "Production-proven" |

---

## 14. Suggested demo (about 4 to 5 minutes)

1. **Problem (30 s):** "When an API upgrades, the old docs quietly become wrong."
2. **The case (30 s):** Blue Button v1 to v2; the old guide was removed; we recovered it; CMS published a list of 35 changes we use as an answer key.
3. **Dashboard, Home page (30 s):** open "About this demo"; point to real data, 2023 booklet, honest scoring, AI cost so far.
4. **Overview (30 s):** severity cards, the three scores table. Say plainly: first score blind, later ones after improving.
5. **Fix these first (45 s):** show `careTeamLinkId` to `careTeamSequence` (CRITICAL, confirmed by HL7's map) and the `ReferralRequest` ghost.
6. **Finding detail (60 s):** old booklet text on the left, v2 truth on the right with differences highlighted, the AI fix, status APPROVED.
7. **Downloads (20 s):** verified Markdown, `llms.txt`, Word file; mention the MCP server for Claude.
8. **Honesty close (30 s):** what did not work (3 unreadable AI fixes, loose scoring, spec not live API) and next step (check docs against the live sandbox).

---

## 15. Suggested slide outline

1. Title: TruthLayer AI.
2. The problem: docs go stale when APIs change.
3. The test case: Blue Button v1 to v2.
4. How it works: spec vs docs, label, fix, approve, publish (use the diagram).
5. What it finds: the six labels and the severity levels.
6. Examples: rename, ghost resource, old sample.
7. Where AI is used (and where it is not).
8. Results: the three-score table with the honesty note.
9. The product: dashboard, GitHub Action, MCP server.
10. What did not work and limits.
11. Next steps: live-API checking, OpenAPI support, writer-note suggestions.
12. Ask or call to action.

---

## 16. Likely questions and honest answers

- **Why not just ask an AI to review the docs?** AI reviews can sound right and be wrong. Here the checking is plain, repeatable code tied to the official spec, so each finding points to an exact rule and location. AI only drafts small edits, and a person approves them.
- **How accurate is it?** Caught 32 of 35 CMS-listed changes, but only the first score (21 of 35) was blind; the improved scores are not an independent test. 67% of the 15 critical/high findings match CMS's list; the rest are real differences CMS did not list (checked for critical/high/medium).
- **Does it work with OpenAPI or my docs?** Not yet: it supports FHIR StructureDefinitions and Markdown today. The approach carries over; new adapters would be needed.
- **Does it call the live API?** No. It reads the spec files. Checking against the live sandbox is the planned next step.
- **What did the AI cost?** About 7 cents over 37 calls, under a hard $1 limit (prices assumed).
- **Is it safe to put online?** The public demo shows saved results, read-only, with no AI key, so it cannot spend money; an optional password gate exists.
- **What about patient data?** None is used. All sample records are CMS's synthetic test data.
- **Why NEEDS_NOTE?** Because the AI itself showed that many findings are real spec changes where the old text never said anything false; calling them WRONG overclaimed.
- **What would you do next?** Live-sandbox checking; OpenAPI support; suggest a short note for NEEDS_NOTE items; prioritise optional-addition noise; fix the 3 unreadable AI samples; deploy and monitor the Action on a real doc repo.

---

## 17. Glossary

- **FHIR:** the healthcare data standard. **STU3** and **R4** are two versions of it (R4 is the stable one).
- **Blue Button 2.0:** CMS's API that gives Medicare beneficiaries' claims data to apps they authorise.
- **StructureDefinition:** the official machine-readable definition of one FHIR resource: its fields, types, counts, rules.
- **Capability statement:** what a FHIR server says it supports (resources, search options).
- **Profile / CARIN Blue Button IG:** extra rules layered on the base standard (CARIN BB for R4; CMS's own Blue Button IG for STU3).
- **Cardinality:** how many times a field may appear (for example 0..1 means optional, 1..1 means required).
- **Value set / binding:** the list of allowed codes for a field, and how strictly it is enforced.
- **Slicing, must-support:** profile rules about named variants of a field and fields a system must handle.
- **BCDA / BFD / DPC / AB2D:** sibling CMS APIs; BFD is the shared data server behind them and Blue Button.
- **MCP (Model Context Protocol):** a standard way to let an AI assistant such as Claude call tools or read files.
- **`llms.txt`:** a plain file that tells AI tools what a documentation site contains.
- **MOCK mode:** a simple built-in stand-in used when no AI is called; always labelled.
- **Drift:** when docs and the real API stop matching.

---

## 18. Where to find things in the repository

| Path | What is there |
|---|---|
| `README.md`, `CHANGELOG.md`, `CLAUDE.md` | Overview, change history, project rules |
| `reports/results.md`, `results-v2.md`, `results-v3.md` | The three scores with full detail and caveats |
| `reports/drift-report.md` and `.json` | The latest findings, "Fix these first" first |
| `reports/first-run/` | The first run's raw reports for comparison |
| `truth/v1-v2-changes.csv` | The 35 CMS-listed changes (the answer key) |
| `truth/SOURCES.md` | Every saved file with URL, date, SHA256, and the failures list |
| `truth/PHASE1-REPORT.md` | Phase 1 report |
| `docs/v1/` | The recovered v1 booklet |
| `data/fhir-defs/` | Official HL7 StructureDefinitions, CARIN and Blue Button profiles, version maps |
| `fixes/proposals.json`, `fixes/cost-ledger.json` | The AI proposals and the budget ledger |
| `publish/` | Verified pages, `llms.txt`, `llms-full.txt`, `export.docx`, `manifest.json` |
| `audit/audit-log.jsonl` | Every check, finding, proposal, approval and publish |
| `tests/` and `tests/fixtures/` | 116 tests and SYNTHETIC test data |
| `truthlayer.yml` | Settings: paths, model, hard limits, thresholds |
| `streamlit_app.py`, `.streamlit/config.toml`, `requirements.txt` | Streamlit Cloud deployment files |

---

## 19. Checklist before you present

- [ ] Open the live demo URL on your phone and on the presenting device; confirm it opens on the saved real run.
- [ ] If it is not deployed yet, use the Streamlit Cloud settings in section 9 (Python 3.12).
- [ ] Have a fallback: run `make app` locally, or show screenshots.
- [ ] Re-read section 6 and section 13 so you describe the scores honestly.
- [ ] Do not paste any API key anywhere. If a key was ever pasted into a chat, revoke it in the Anthropic console and make a new one.
- [ ] Know the "what did not work" list (section 12); presenting it openly builds trust.
- [ ] Prepare one sentence for the "next step" question: checking docs against the live sandbox API.
