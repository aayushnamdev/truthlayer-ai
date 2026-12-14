# TruthLayer AI

[![CI](https://github.com/aayushnamdev/truthlayer-ai/actions/workflows/ci.yml/badge.svg)](https://github.com/aayushnamdev/truthlayer-ai/actions/workflows/ci.yml)
[![Drift check](https://github.com/aayushnamdev/truthlayer-ai/actions/workflows/truthlayer-check.yml/badge.svg)](https://github.com/aayushnamdev/truthlayer-ai/actions/workflows/truthlayer-check.yml)

**Catches outdated API documentation before an AI assistant repeats it.**

### [▶ Try the live demo](https://truthlayer-ai-utxcesmwjzrpbleewyus2v.streamlit.app/)  ·  [How it works](#how-it-works)  ·  [Run it yourself](#run-it-yourself)

![TruthLayer dashboard overview: 4 critical findings, 32 of 35 CMS changes caught, 0.32 second run, about 7 cents of AI](assets/screenshots/overview.png)

> The live demo shows a saved real run. It is read only and never calls the AI. If it says the app is asleep, press the wake button and give it a minute.

---

## The problem in 20 seconds

You ask your company's AI assistant where today's event is. It says *"Fourth floor, Conference room B"*, completely sure. You are sitting on the ground floor.

The AI wasn't wrong. **Its documentation was.**

The same thing happens with APIs. Developers keep changing the API, the documentation falls behind, and today almost nobody reads the documentation themselves. We ask Copilot, Claude or Gemini, they read the old pages, and they give a confident wrong answer. A smarter model does not fix this. It explains the wrong answer more convincingly.

**Don't fix the AI. Fix its documentation.**

---

## Results on a real API

Tested on the US government's **CMS Blue Button 2.0 Medicare API**, from v1 (FHIR STU3) to v2 (FHIR R4). The old v1 documentation had been deleted from CMS's website, so it was recovered from CMS's own public GitHub history.

| | |
|---|---|
| **21 of 35** | changes from CMS's own list, caught on the first, blind run |
| **32 of 35** | caught after improving the tool (not a blind test) |
| **Under 1 second** | for the full check |
| **About 7 cents** | total AI cost, 37 calls, under a hard $1 limit |

Only the first score was blind. The full story is in [The honesty rule](#the-honesty-rule-and-the-scores).

---

## How it works

```mermaid
flowchart LR
  A[Old API spec] --> C[1. Compare specs<br/>plain code]
  B[New API spec] --> C
  D[Existing documentation] --> E
  C --> E[2. Check and label<br/>plain code]
  E --> F[3. Fix and double check<br/>AI: Claude Haiku]
  F --> G[4. Human approves]
  G --> H[5. Publish + MCP server]
  H --> I[AI assistants]
```

1. **Compare the specs.** It lines up the old and new official API definitions and lists what changed, was renamed or is gone.
2. **Check and label.** It reads the documentation line by line, asks "is this still true?", and labels every problem, critical ones first.
3. **Fix and double check.** For critical and high findings only, Claude Haiku drafts a small fix. It also checks the tool's own work, and sometimes says "this line isn't wrong, it just needs a note".
4. **Human approves.** Nothing is published without a yes.
5. **Publish.** Verified pages, `llms.txt`, a Word copy and an audit log, plus an MCP server so any AI assistant can ask the verified documentation directly.

Finding problems is plain, repeatable code. AI only drafts fixes and reviews them.

**Fix these first:** the critical and high findings from the real run.

![Fix these first list: renamed fields such as careTeamLinkId and diagnosisLinkId, and the ReferralRequest resource that no longer exists](assets/screenshots/fix-these-first.png)

**Finding detail:** the old documentation next to the v2 truth, and a real AI fix that a human approved.

![Finding detail: diagnosisLinkId in the old booklet, diagnosisSequence in v2, fix drafted by claude-haiku-5-5 and approved](assets/screenshots/finding-detail.png)

---

## Where the AI is

1. **Built with AI.** Vibe coded end to end with Claude Code, using Opus 5.5.
2. **AI checks the work.** Claude Haiku 5.5 writes the fixes and questions the tool's findings, under a hard $1 limit. A person approves every change.
3. **Built for AI.** Its own MCP server lets any AI assistant query the verified documentation directly.

---

## Run it yourself

You need **Python 3.11 or newer** and **git**. No API key is needed: without one, TruthLayer runs in **MOCK mode**, where all the checking is the same and only the AI fixes are replaced by a labelled stand-in.

### macOS and Linux

```bash
git clone https://github.com/aayushnamdev/truthlayer-ai
cd truthlayer-ai
python3 -m venv .venv
source .venv/bin/activate
pip install -e ".[dev]"
truthlayer app
```

### Windows (PowerShell)

```powershell
git clone https://github.com/aayushnamdev/truthlayer-ai
cd truthlayer-ai
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install -e ".[dev]"
truthlayer app
```

If PowerShell refuses to run the activate script, use Command Prompt instead and run `.venv\Scripts\activate.bat` in place of the fourth line.

`truthlayer app` opens the dashboard at **http://localhost:8501**, on the saved real run.

### Then try

| Command | What you'll see |
|---|---|
| `truthlayer check` | The full drift check on the Blue Button case: 155 findings, 4 critical. It ends with `FAIL` and exit code 1 **on purpose**, because the old booklet really is out of date. |
| `truthlayer review` | The AI's proposed fixes, before and after. |
| `truthlayer demo` | The whole pipeline on small SYNTHETIC test files, written to `demo-output/`. |
| `pytest -q` | The test suite (116 tests, no AI calls). |

On macOS and Linux, `make install`, `make app`, `make demo` and `make test` are shortcuts for the same steps.

> **Note:** `truthlayer run` and `make run` stop with an error on a fresh clone. That is a safety guard: `fixes/proposals.json` holds the real AI proposals, and a MOCK run would overwrite them. Only pass `--overwrite` on a copy you don't mind changing.

### Use the real AI (optional)

Copy `.env.example` to `.env` and add your `ANTHROPIC_API_KEY`. Then:

```bash
truthlayer ai-test        # ONE real call, shows the real token use
truthlayer fix --live     # real fixes, inside the cost limit
```

The key is read only from the environment or `.env` (which git ignores). It is never printed, logged or saved.

---

## What's next

- **OpenAPI support**, so it works beyond healthcare FHIR APIs.
- **Confluence connector**, to check documentation where teams actually keep it.
- **Live API checks**, as a second source of truth, so a wrong spec gets caught too.

---

## More detail

<details>
<summary><b>All commands</b></summary>

| Command | What it does |
|---|---|
| `truthlayer check [--fail-on SEVERITY]` | Find drift and style problems; write `reports/drift-report.md` ("Fix these first" first) and `.json`. Exit 1 if a finding at or above the threshold exists. |
| `truthlayer style` | Run only the style rules (`rules/healthplan-style.yml`, SYNTHETIC). |
| `truthlayer fix [--live] [--max-calls N] [--retry-unparseable]` | Make fix proposals (PENDING). MOCK unless `--live` and a key. |
| `truthlayer ai-test` | One real AI call to measure real tokens before a full run. |
| `truthlayer review [--pending]` | Show proposals as before/after. |
| `truthlayer approve ID` / `approve --auto-approve-high` / `reject ID` | Decide. Auto only for HIGH-confidence changes; recorded as approver `auto`. |
| `truthlayer publish` | Write `publish/` (pages, `llms.txt`, `llms-full.txt`, `export.docx`). Only APPROVED fixes are applied. |
| `truthlayer run [--auto-approve-high] [--live] [--overwrite]` | check + fix + approve + publish, with timing. |
| `truthlayer app [--host 0.0.0.0]` | Start the web dashboard. `--host 0.0.0.0` lets a phone on the same Wi-Fi open it (no password, so home Wi-Fi only). |
| `truthlayer demo` | Everything on the SYNTHETIC fixtures. |
| `truthlayer serve-mcp` | Start the MCP server. |
| `truthlayer score CSV` | Score against a ground-truth list. Only after tuning is finished. |

</details>

<details>
<summary><b>Labels and severity</b></summary>

**Labels:** WRONG (the text states something now false), NEEDS_NOTE (it only names a field whose rules changed), GHOST (it describes something that no longer exists), EXAMPLE (only a sample shows the old shape), MISSING (new in v2 and never mentioned), UNVERIFIABLE (headers and policies no spec can prove; a human checks).

**Severity:** CRITICAL (removed, renamed or now-required things named in the text), HIGH (wrong examples and rule changes), MEDIUM (missing required items), LOW (missing optional additions). Low-confidence findings say "ask a human".

</details>

<details>
<summary><b>Connect the MCP server to Claude</b></summary>

The server reads only `publish/` and `reports/`. Tools: `search_docs(query, api_version)`, `get_page(id)`, `get_drift_report()`, `get_change(element)`.

Claude Code:
```bash
claude mcp add truthlayer -- truthlayer --root /full/path/to/truthlayer-ai serve-mcp
```

Claude Desktop, in `claude_desktop_config.json`:
```json
{ "mcpServers": { "truthlayer": { "command": "truthlayer", "args": ["--root", "/full/path/to/truthlayer-ai", "serve-mcp"] } } }
```

</details>

<details>
<summary><b>Cost and safety limits</b></summary>

Set in `truthlayer.yml`. Hard limit **$1.00** per ledger (`fixes/cost-ledger.json`), checked **before every call**; at most **25 calls** per run (retries count); model **claude-haiku-5-5 only**; **400** output tokens; only **CRITICAL and HIGH** findings are sent. Prices in the file are assumptions, and the check doubles them, so a wrong guess still stays under the limit. The AI runs only with `--live` or a dashboard button, never on page load.

</details>

<details>
<summary><b>The honesty rule and the scores</b></summary>

Detection was built and tuned only from the v1/v2 definitions, the docs and SYNTHETIC fixtures. CMS's own list of 35 changes (`truth/v1-v2-changes.csv`) is opened only at the scoring step. The first score is kept unchanged; later improvements are reported separately with every change listed.

| | First score (`reports/results.md`, blind) | Second score (`reports/results-v2.md`, **not blind**) |
|---|---|---|
| CMS changes caught | 21 of 35 (60%) | 32 of 35 (91%) |
| Missed | 12 | 1 |
| Findings (all) | 65 | 155 |
| Strict precision (on CMS's list) | 43% | 28% (the extra findings are real differences CMS did not list) |

A third score (`reports/results-v3.md`) splits WRONG into WRONG (3) and NEEDS_NOTE (17); recall stays 32 of 35, and the precision of CRITICAL plus HIGH findings rises from 42% to 67%.

The second score was taken after seeing what the first one missed, so it shows known gaps being closed, not an independent test. The answer file was also written earlier in the same build session, so the fair claim is "built blind to the file". The real AI fixer ran 37 calls in total, about $0.07 at the assumed prices.

</details>

<details>
<summary><b>Limitations</b></summary>

- It compares documentation with the machine-readable spec, not with the live API.
- It reads FHIR definitions and Markdown documentation today; OpenAPI needs a new reader.
- HTTP headers, policies and prose-only rules cannot be proven; they are listed as UNVERIFIABLE for a human.
- Renames not in HL7's official maps are guesses and always say "ask a human".
- Matching documentation text to fields is rule-based and cautious, so it can miss loosely worded passages.
- Many findings are low-value optional additions (LOW).
- Only Patient, Coverage and ExplanationOfBenefit are modelled.
- Three AI fixes for JSON samples (P-008, P-010, P-017) are still unusable.
- The Dockerfile has not been tested yet.
- It is a prototype on one real case, not yet used by a documentation team.

</details>

<details>
<summary><b>GitHub Action and CI</b></summary>

`.github/workflows/truthlayer-check.yml` runs TruthLayer in MOCK mode (no key, no AI) when files in `data/` or `docs/` change. It uploads the report, writes a job summary, and **fails when CRITICAL drift exists**, like a gate on every release. Change the threshold with the repository variable `TRUTHLAYER_FAIL_ON`, the `fail_on` input of a manual run, or `thresholds.fail_on_severity` in `truthlayer.yml`. The bundled Blue Button booklet really is out of date, so this repo's own check fails by design.

`.github/workflows/ci.yml` runs pytest, ruff and mypy on every push, with no AI calls.

</details>

<details>
<summary><b>Docker (untested)</b></summary>

```bash
docker build -t truthlayer .
docker run -p 8501:8501 truthlayer                        # MOCK mode
docker run -p 8501:8501 -e ANTHROPIC_API_KEY truthlayer   # with the real AI
```

</details>

<details>
<summary><b>Deploy your own live demo</b></summary>

On share.streamlit.io choose this repository, branch `main`, main file `streamlit_app.py`, and Python 3.12. The app opens on the saved real run (read only) and needs no secrets. The optional secret `APP_PASSWORD` puts a password in front of it. **Never** add an `ANTHROPIC_API_KEY` to a public app.

</details>

<details>
<summary><b>Data and provenance</b></summary>

Every saved source file is listed in `truth/SOURCES.md` with its URL, date and SHA256. Anything written for the project (style rules, test fixtures) is marked SYNTHETIC. See `CHANGELOG.md` for what changed between versions.

</details>

---

**Built by Aayush Namdev**, PAT, ELS Digital Learning, Cognizant.
Want to talk about it? Message **Aayush Namdev** on Teams.
