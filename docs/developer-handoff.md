# ClaimLens — Developer Handoff (MVP)

> **Read this first.** This document turns [`concept-definition.md`](concept-definition.md) into a buildable MVP plan.
> It covers what to build, the tech to use, the data model, every rule, the screens, privacy, testing and a phased roadmap.
> Items marked **⚠ Verify** depend on current Indian insurance regulations or policy wording and must be checked before going live.

---

## 0. Decisions already made (with the product owner)

| Topic | Decision |
|---|---|
| Target users | **All three equally**: hospital billing desks, TPA/insurer claim processors, patients and families. The report has a **Simple** view (patients) and a **Detailed** view (professionals). |
| App type | **Simple web app**: upload documents → see report on screen → download as PDF. |
| Document formats | **Anything**: digital PDFs, scanned PDFs, phone photos (JPG / PNG / HEIC / WEBP), mixed English and regional languages. |
| Test data | **A few real sample sets** are available. The developer must also create **synthetic claims** for wider coverage. |
| Accounts / storage | **No login, no database.** Files are processed and then deleted. |
| Tech stack | **Python (FastAPI) backend + React (Vite + TypeScript) frontend.** |
| Hosting | **Not decided.** Build to run locally with Docker so it can move to any cloud later. |
| Rules | **All four groups**: core checks, policy deductions, non-payable items, math and identity checks. |
| Team / timeline | **1 developer, the project owner, building with Claude's help. No fixed deadline.** Work is split into phases, each with "Done when…" criteria. |
| Open source | **Yes, public from day one.** Licence: **Apache License 2.0**. |
| Ownership | **Copyright held by the project owner personally** (Suhani Salan). Contributors keep their own copyright but license their work to the project under Apache 2.0 with a DCO sign-off (Section 20). |

---

## 1. Project summary

**What:** ClaimLens checks a hospital insurance claim from end to end. It reads every claim document, finds where the documents disagree, and explains each mismatch with a citation to the exact document and page, or to the policy clause.

**Why:** A single hospital claim is spread across many documents from the hospital, pharmacy, lab, insurer and TPA. Patients and billing teams often see deductions they can't explain, and checking every line by hand is slow and error-prone.

**Who:** Hospital billing desks, TPA/insurer processors, patients and families.

**Key principle (do not break this):**
> **Claude reads and explains. Python rules decide.**
> A discrepancy can **only** be raised by a deterministic Python rule. Claude never decides that something is wrong. It extracts data and explains rule results in words. Running the same input with the same extracted data must always give the same discrepancies.

---

## 2. MVP scope

### In scope
- Upload 1–N documents for **one claim** at a time (any format listed above).
- Automatic **document type detection**. The user can correct it.
- **Structured extraction** of key values with page-level citations.
- A **review screen** where the user can see and correct low-confidence values before the rules run.
- **18 deterministic rules** (Section 8) plus a **payable-amount calculator** (Section 9).
- **Plain-language + detailed explanations** for every discrepancy.
- A **report** on screen and as a **downloadable PDF**.
- **No data retention:** everything is deleted after the job ends or expires.

### Out of scope (MVP)
- Judging medical necessity or clinical correctness.
- Fraud detection.
- Submitting claims, disputes or grievances on the user's behalf.
- User accounts, login, saved history, multi-claim dashboards.
- Output in Hindi or regional languages. Input in those languages **is** supported, but explanations are in English for now.
- Integration with hospital HIS, TPA portals or insurer systems.
- Bulk or batch processing of many claims at once.

---

## 3. Gaps in the concept file and how the MVP resolves them

| # | Gap in concept | MVP resolution |
|---|---|---|
| 1 | Input handling not defined (formats, size, duplicates, passwords, bad photos) | Accept PDF, JPG, PNG, HEIC, WEBP. Limits: **25 MB per file, 150 pages per claim** (configurable). Remove exact duplicates by file hash. Ask for the password on password-protected PDFs, or reject them with a clear message. Flag blurry or unreadable pages; never silently skip them. |
| 2 | No document classification step | A Claude **classify** step labels each file/page range as one of 7 types or "Other". The user can change the type on the upload screen. Several documents of the same type are allowed (e.g. 3 lab reports, 2 pharmacy invoices). |
| 3 | No data model | Pydantic schemas for every document type (Section 7). Every value carries `doc_id`, `page`, `source_text`, `confidence`. |
| 4 | Only 4 example rules, with no formulas | Full rules catalogue with inputs, logic, rupee-impact formula and tolerance (Section 8). |
| 5 | Missing documents not handled | Each rule declares the documents it needs. If any are missing, the rule returns **NOT_CHECKED** with a reason. It never returns PASS. The report lists "Checks not performed" and "Documents missing". |
| 6 | Matching problems (brand vs generic names, wording, formats, OCR errors) | A normalisation layer in Python: dates → ISO, amounts → paise integers, names → normalised case and spacing. Fuzzy matching (rapidfuzz) with thresholds. Claude extraction also returns a `generic_name` for medicines where it can. Uncertain matches are flagged as "Possible mismatch – needs review", not hard discrepancies. |
| 7 | No citation format | A standard `Evidence` object: `{doc_id, doc_type, file_name, page, source_text, clause_id?}`. The UI shows "Hospital Bill, p.3" and opens the page image on click. |
| 8 | Nothing stops Claude from inventing issues | The explain step receives **only** the rule output + evidence. It must return schema-validated JSON. Python checks that any citation it returns exists in the evidence list, and rejects anything else. |
| 9 | Low-confidence extraction | Each value has `confidence: high / medium / low`. Low/medium values are highlighted on the review screen for the user to confirm or edit. Rules note when they used a value the user edited. |
| 10 | Payable amount logic undefined | A fixed, documented deduction order (Section 9) produces `payable_computed`, which is compared with the insurer's `paid`. |
| 11 | Report details undefined | Report layout defined in Section 12. Severity levels: High / Medium / Low based on rupee impact. |
| 12 | Privacy and compliance | DPDP Act 2023-aligned handling: consent notice, no storage, no document text in logs, API key on the server only, auto-delete (Section 13). |
| 13 | Multi-audience language | Two explanations per discrepancy: `explanation_simple` (Class-8 reading level, no jargon) and `explanation_detailed` (with clause/page references and maths). |
| 14 | No quality measurement | Unit tests per rule, golden test claims, extraction accuracy targets, determinism test (Section 15). |
| 15 | Cost and limits | Page cap, per-job token/cost logging (numbers only, no content), progress display, retries with back-off, timeouts. |

---

## 4. User flow

```
[1] Upload        → User drags in all claim files. Sees consent notice. Clicks "Check claim".
[2] Classify      → App detects each document's type. User can fix wrong types. Missing types are shown.
[3] Processing    → Progress bar: Reading documents (x/y) → Checking rules → Writing explanations.
[4] Review        → Key extracted values (dates, totals, limits, authorised/paid amounts) shown with
                    source page. Low-confidence values highlighted. User may edit, then "Run checks".
[5] Report        → Totals cards + discrepancies sorted by ₹ impact + Simple/Detailed toggle +
                    click a citation to see the page. "Checks not performed" section.
[6] Download      → Report as PDF.
[7] Finish        → "Delete now" button. Otherwise everything auto-deletes after 60 min.
```

The review step (4) can be skipped by the user ("Skip review"). It is still shown when there are low-confidence values in fields that rules depend on.

---

## 5. Architecture

```
┌─────────────────────────┐        HTTPS/JSON        ┌──────────────────────────────────────────────┐
│  React web app (Vite)   │ ───────────────────────► │  FastAPI backend (Python 3.12)               │
│  Upload / Review /      │ ◄─────────────────────── │                                              │
│  Report / PDF download  │   polling job status     │  Job store (in-memory dict + temp folder)    │
└─────────────────────────┘                          │                                              │
                                                     │  PIPELINE (one job = one claim)              │
                                                     │  1. Ingest     – validate, hash, split pages │
                                                     │                  render page images (pdfium) │
                                                     │  2. Classify   – Claude: doc type per file   │
                                                     │  3. Extract    – Claude: structured JSON per │
                                                     │                  doc type, with page cites   │
                                                     │  4. Normalise  – Python: dates, ₹, names     │
                                                     │  5. Rules      – Python: R01–R18 + payable   │
                                                     │  6. Explain    – Claude: words for each      │
                                                     │                  discrepancy (no new issues) │
                                                     │  7. Report     – JSON + HTML → PDF           │
                                                     │  8. Cleanup    – delete temp folder          │
                                                     └───────────────┬──────────────────────────────┘
                                                                     │ Anthropic API (server side only)
                                                                     ▼
                                                               Claude models
```

- **Stateless:** no database. Each job has an in-memory record + a temp folder `tmp/jobs/{job_id}/`. A background task deletes both after completion + TTL (default 60 min) or on `DELETE`.
- **Async:** the pipeline runs as a FastAPI background task (or `asyncio` task). Extraction calls for different documents run **in parallel** (limit with a semaphore, e.g. 4 at once).
- **Single process** is enough for the MVP. If this later needs to scale, swap the in-memory store for Redis and add a worker queue (RQ/Celery). This is not needed now.

---

## 6. Tech stack

> **Licence rule for every dependency:** the project is Apache 2.0, so only use dependencies under **permissive licences** (MIT, BSD, Apache 2.0, ISC, PSF, MPL 2.0 is acceptable). **Do not add GPL or AGPL dependencies.** For example, PyMuPDF is AGPL and is deliberately **not** used. The licences shown below must be re-checked when versions are pinned (see Section 20.5).

### Backend
| Tool | Licence | Purpose | Why |
|---|---|---|---|
| Python 3.12 | PSF | Language | Matches "Python rules decide"; strong PDF and data libraries |
| FastAPI + Uvicorn | MIT / BSD-3 | Web API | Fast, async, automatic OpenAPI docs |
| Pydantic v2 | MIT | Schemas and validation | Same models validate Claude output, API I/O and rule inputs |
| `anthropic` Python SDK | MIT | Claude API calls | Official SDK; native PDF and image input; tool use for structured JSON |
| `pypdfium2` | Apache-2.0 / BSD-3 | Open PDFs (incl. password), count/split pages, render page images | Permissive alternative to PyMuPDF; uses Google's PDFium engine |
| `pypdf` (optional) | BSD-3 | Simple PDF metadata / encryption checks | Pure Python |
| Pillow | MIT-CMU (HPND) | Read and resize photos, auto-rotate from EXIF | Phone photos |
| `pillow-heif` | BSD-3 (wheels bundle LGPL libheif/libde265) | HEIC (iPhone) photos → JPEG | Only *used* as a library, not copied into our repo, so it is OK. Mention it in `THIRD_PARTY_LICENSES.md`. Can be made optional. |
| `rapidfuzz` | MIT | Fuzzy matching of item and medicine names | Fast, deterministic |
| `python-dateutil` | Apache-2.0 / BSD | Parse Indian date formats (DD/MM/YYYY, 12-Jan-24) | Use `dayfirst=True` |
| Jinja2 + WeasyPrint | BSD-3 | HTML report → PDF | Same template for screen and PDF. WeasyPrint needs Pango; easiest inside Docker. |
| `python-multipart` | Apache-2.0 | File uploads | Needed by FastAPI |
| pytest + pytest-asyncio | MIT / Apache-2.0 | Tests | |
| ruff + black | MIT | Lint and format | |
| `pip-licenses` | MIT | Lists the licences of all Python dependencies | Used in CI licence check |

### AI (Claude)
- Use the **Anthropic API** with **native PDF document input** (send the PDF) and **image input** (send photos). **No separate OCR library is needed** for the MVP, because Claude reads scanned pages, photos and regional-language text directly.
- Use **tool use with a JSON schema** (generated from the Pydantic model) so extraction output is always structured, then validate it with Pydantic.
- **Models are configurable by env var:**
  - `CLAIMLENS_EXTRACT_MODEL` default `claude-sonnet-5-5` (good balance of cost and accuracy).
  - `CLAIMLENS_HARD_MODEL` default `claude-opus-5-5`, used for retries when validation fails or confidence is low on key fields.
  - `CLAIMLENS_EXPLAIN_MODEL` default `claude-sonnet-5-5`.
- Use `temperature=0` for classify and extract.
- Large documents: send per document. If a document has > ~50 pages, split it into page chunks and merge the results (keep original page numbers).
- **Fallback (only if needed):** Tesseract OCR, if testing shows Claude struggles with some scans. Not planned for the MVP.

### Frontend
| Tool | Licence | Purpose |
|---|---|---|
| React 18 + Vite + TypeScript | MIT / MIT / Apache-2.0 | App framework |
| Tailwind CSS | MIT | Styling |
| `react-dropzone` | MIT | Drag-and-drop upload |
| TanStack Query | MIT | API calls + polling job status |
| React Router | MIT | Pages: Upload → Review → Report |
| Plain `<img>` of the rendered page | — | Show the cited page when a citation is clicked (backend serves page PNGs) |
| `license-checker` (dev only) | BSD-3 | Lists the licences of all npm dependencies for the CI check |

### Dev / Ops
- **Docker + docker-compose** (backend + frontend). This runs on any laptop now and moves to any cloud later (Render, Railway, AWS, Azure).
- `.env` file for `ANTHROPIC_API_KEY` and config. **Never commit it.** Provide `.env.example`.
- **Bring your own API key:** the code is free, but each person who runs ClaimLens uses their **own** Anthropic API key and pays for their own usage. The README must explain this.
- **GitHub Actions** (CI): tests, lint, licence check, secret scanning on every push and pull request.
- **pre-commit hooks:** ruff, black, `detect-secrets` (or gitleaks) to block API keys and personal data before they are committed.

---

## 7. Data model

All amounts are stored as **integer paise** internally (₹1 = 100 paise) to avoid floating-point errors. They are shown as ₹ with Indian digit grouping (₹1,23,456.00).

### 7.1 Building blocks

```python
class Evidence(BaseModel):
    doc_id: str            # e.g. "doc_03"
    doc_type: DocType
    file_name: str
    page: int              # 1-based, page within that file
    source_text: str       # short exact snippet as it appears (≤ 200 chars)
    clause_id: str | None  # for policy clauses, e.g. "4.2(b)"

class Field[T](BaseModel):           # wraps every extracted value
    value: T | None                  # None if not found — never guessed
    evidence: Evidence | None
    confidence: Literal["high", "medium", "low"]
    user_edited: bool = False

class DocType(str, Enum):
    HOSPITAL_BILL, DISCHARGE_SUMMARY, PHARMACY_INVOICE, LAB_REPORT,
    POLICY, PREAUTH_LETTER, SETTLEMENT_LETTER, OTHER
```

### 7.2 Common identity fields (extract from every document when present)
`patient_name`, `age`, `gender`, `policy_number`, `claim_number`, `uhid_ip_number`, `hospital_name`, `insurer_name`, `tpa_name`.

### 7.3 Per-document fields

**Hospital bill**
- `bill_number`, `bill_date`, `admission_date`, `discharge_date` (date + time if shown)
- `room_category` (General / Semi-private / Private / Deluxe / ICU…), `room_rent_per_day`, `room_days_billed`
- `line_items[]`: `{category, description, date, qty, rate, amount, gst_rate?, gst_amount?}`
  - category ∈ room, ICU, nursing, doctor/consultation, surgeon/OT, anaesthesia, investigations/lab, radiology, pharmacy/medicines, consumables, implants, procedures, admin/registration, other
- `subtotal`, `discount`, `gst_total`, `grand_total`, `advance_paid`, `amount_due`

**Discharge summary**
- `admission_date`, `discharge_date`, `diagnosis[]` (with ICD code if printed), `procedures[]`
- `room_type_stayed` (if mentioned), `icu_days` (if mentioned)
- `medicines_prescribed[]` (during stay and at discharge): `{name, generic_name?, dose, frequency, duration}`
- `treating_doctor`

**Pharmacy invoice** (may be several)
- `invoice_number`, `invoice_date`
- `items[]`: `{name, generic_name?, batch, expiry, qty, mrp, rate, amount, gst_rate?}`
- `total`

**Lab report** (may be several)
- `report_date`, `tests[]`: `{test_name, date, amount?}`

**Insurance policy**
- `policy_number`, `sum_insured`, `policy_period_start/end`
- `room_rent_limit`: `{type: "fixed_per_day" | "percent_of_si" | "room_category" | "no_limit", value, clause}`
- `icu_limit`: same shape
- `co_pay_percent` (+ conditions, e.g. age-based), `deductible_amount`
- `sub_limits[]`: `{condition_or_procedure, limit_amount_or_percent, clause}`
- `proportionate_deduction_applies: bool` + clause
- `waiting_periods[]`: recorded only (the MVP does not judge them)
- `exclusions[]`: text + clause (recorded only)

**TPA pre-authorisation letter**
- `preauth_number`, `date`, `authorised_amount` (initial + any enhancements as a list), `approved_room_category`, `approved_admission_date`, `expected_los_days`, `conditions[]`

**Insurer settlement letter**
- `claimed_amount`, `approved_amount`, `paid_amount`, `payment_date`, `utr/reference`
- `deductions[]`: `{description, amount, reason_text, reason_category?}`
- `co_pay_applied`, `deductible_applied`

### 7.4 Output models

```python
class RuleResult(BaseModel):
    rule_id: str                     # "R04"
    rule_name: str
    status: Literal["PASS", "DISCREPANCY", "POSSIBLE", "NOT_CHECKED"]
    rupee_impact_paise: int          # 0 if not applicable
    severity: Literal["HIGH", "MEDIUM", "LOW"] | None
    facts: dict                      # the numbers the rule used (e.g. limit, billed, days)
    evidence: list[Evidence]
    not_checked_reason: str | None

class Discrepancy(RuleResult):
    title: str                       # short, e.g. "Room rent above policy limit"
    explanation_simple: str          # from Claude
    explanation_detailed: str        # from Claude

class ClaimTotals(BaseModel):
    billed: int
    authorised: int | None
    payable_computed: int | None     # from Section 9
    claimed: int | None
    approved: int | None
    paid: int | None
    gap_paid_vs_payable: int | None
```

**Severity (configurable):** HIGH ≥ ₹10,000 or any identity mismatch. MEDIUM ₹1,000 – ₹9,999. LOW < ₹1,000. `POSSIBLE` = an uncertain match (e.g. fuzzy name). It is shown separately as "Needs a human look".

---

## 8. Rules catalogue

Rules are **pure Python functions** `rule(claim: NormalisedClaim, cfg: Config) -> RuleResult`, registered in a `RULES` registry. Each one declares the documents it `requires`. If any are missing → `NOT_CHECKED`.
Default tolerance for amount equality: **±₹1 or ±0.5%, whichever is larger** (configurable).

### Group A — Core checks

| ID | Name | Needs | Logic | Rupee impact |
|---|---|---|---|---|
| R01 | Days billed vs days stayed | Bill, Discharge summary | `stay_days = discharge_date − admission_date` (count nights; config option `count_admission_day=True` adds 1). Compare with `room_days_billed` (and ICU days billed vs ICU days if both present). Flag if billed > stay (+ tolerance 0 days). | `(billed_days − stay_days) × room_rent_per_day` |
| R02 | Bill vs authorised amount | Bill, Pre-auth | `authorised = initial + enhancements`. Flag if `grand_total > authorised`. Information only: the patient may have to pay the difference unless an enhancement was asked for. | `grand_total − authorised` |
| R03 | Medicines billed vs prescribed | Bill or Pharmacy invoice, Discharge summary | For each billed medicine, fuzzy-match (name or generic, rapidfuzz `token_set_ratio`) against prescribed medicines. ≥ 90 match = OK. 75–89 = POSSIBLE. < 75 = DISCREPANCY "billed but not prescribed". | Sum of amounts of unmatched items |
| R04 | Room rent vs policy limit | Bill, Policy | Compute the eligible rent/day from `room_rent_limit` (fixed ₹, or % of SI, e.g. 1% SI). Flag if `room_rent_per_day > eligible`. Also flag if the room category is above the pre-auth approved category (if a pre-auth exists). | `(rent − eligible) × days` (direct excess only; the knock-on effect is in R05) |

### Group B — Policy deductions

| ID | Name | Needs | Logic | Rupee impact |
|---|---|---|---|---|
| R05 | Proportionate deduction | Bill, Policy, (Settlement) | If the room is above the limit and the policy applies proportionate deduction: `ratio = eligible_rent / actual_rent`. Apply it to **associated charges** (doctor visits, nursing, OT, etc.). **Exclude** categories set in config: default pharmacy/medicines, consumables, implants, diagnostics, ICU. **⚠ Verify** the excluded list against the current IRDAI master circular and the policy wording. If a settlement exists, compare its stated proportionate deduction with the computed one. | Computed deduction. If a settlement exists: `insurer_deducted − computed` (over-deduction) |
| R06 | Co-pay | Policy, Settlement (or Bill for an estimate) | `expected_copay = copay% × amount after earlier deductions` (order in Section 9). Compare with the settlement co-pay. | `applied − expected` |
| R07 | Deductible | Policy, Settlement | Check the deductible applied once and equals the policy deductible. | `applied − policy_deductible` |
| R08 | Disease / procedure sub-limit | Policy, Discharge summary, Bill | Match diagnosis/procedure to `sub_limits` (fuzzy + keyword list, e.g. cataract, hernia, knee replacement). If matched: flag if the bill exceeds the sub-limit (info), and check the settlement applied the right limit. | Excess over the sub-limit, or a wrong cap on the settlement |
| R09 | ICU limit | Bill, Policy | Same as R04 for ICU charges per day. | `(icu_rate − limit) × icu_days` |
| R10 | Sum-insured cap | Policy, Bill/Settlement | Flag if the payable amount is above the remaining sum insured (if stated), or if the approved amount is above the SI. | `approved − SI` or info |

### Group C — Non-payable items

| ID | Name | Needs | Logic | Rupee impact |
|---|---|---|---|---|
| R11 | IRDAI non-payable items | Bill (and/or Pharmacy) | Match each line item against `data/irdai_non_payable.json` (versioned list: gloves, admission kit, registration fee, etc., each with synonyms). Use rapidfuzz + synonyms. Two outputs: (a) items on the bill that are non-payable, which **explains** expected deductions to the patient; (b) items the **insurer deducted as non-payable that are NOT on the list**, which is a possible wrong deduction. **⚠ Verify** the list against the latest IRDAI guidance (list of items not payable / subsumed into room or procedure charges). | (a) item amount (info); (b) wrongly deducted amount |
| R12 | Deductions without a clear reason | Settlement | Flag any settlement deduction with an empty or generic reason ("as per policy", "others") and no clause reference. | Deduction amount |

### Group D — Math & identity

| ID | Name | Needs | Logic | Rupee impact |
|---|---|---|---|---|
| R13 | Line items add up | Bill (also Pharmacy) | `Σ line amounts − discount + GST == grand_total` within tolerance. | Difference |
| R14 | Qty × rate = amount | Bill, Pharmacy | Per line, within tolerance. Pharmacy: also flag `rate > MRP`. | Per-line difference; `(rate − MRP) × qty` |
| R15 | GST check | Bill, Pharmacy | Recompute GST per line where the rate is shown. Flag GST on items that are normally exempt (in-patient healthcare services), and room-rent GST rules (e.g. non-ICU rooms above a threshold per day). **⚠ Verify** the current GST rates and thresholds. Configure them in `data/gst_rules.json`. | Difference in GST |
| R16 | Identity consistent | Any 2+ docs | Compare patient name (fuzzy ≥ 85, ignoring titles like Mr/Mrs/Smt), policy number (exact after removing spaces/dashes), admission/discharge dates, and hospital name across all documents. | 0 (identity issue). Always HIGH severity because it can cause rejection |
| R17 | Duplicate line items | Bill, Pharmacy | The same description + date + amount appears twice, or the same pharmacy item (batch + date) is billed on both the hospital bill and the pharmacy invoice. | Duplicate amount |
| R18 | Settlement math | Settlement | `approved − Σ deductions − copay − deductible == paid` and `claimed == bill grand_total` (within tolerance). | Difference |

**Rule-writing standards**
- No Claude calls inside rules. No randomness. No current-time dependence.
- Every DISCREPANCY must carry at least one `Evidence` from each document involved.
- Every threshold lives in `config/rules.yaml`, not hard-coded.
- Each rule has its own test file with PASS, DISCREPANCY and NOT_CHECKED cases.

---

## 9. Payable-amount engine

This computes what the insurer **should** pay, so it can be compared with what was paid. It runs after the rules and uses the same normalised data.

**Default order (configurable; ⚠ Verify against policy wording, since insurers differ):**
1. Start with the **bill grand total**.
2. Remove **non-payable items** (R11 list).
3. Apply the **room-rent / ICU cap** and the **proportionate deduction** (R04, R05, R09).
4. Apply **disease / procedure sub-limits** (R08).
5. Subtract the **deductible** (R07).
6. Apply **co-pay %** (R06).
7. Cap at the **sum insured** (R10).
8. Result = `payable_computed`. Compare with `paid`. The gap is shown at the top of the report.

Every step is recorded as a line in a "How we calculated payable" table in the report (step, amount before, deduction, amount after, source clause). If an input is missing, the engine stops at that step and shows "Cannot compute beyond step N: <reason>".

---

## 10. Claude prompts & guardrails

### 10.1 Classify
- Input: the first 2 pages of each file (as PDF or image).
- Output (tool schema): `{doc_type, confidence, page_ranges?}`. If one PDF contains several documents (common with scanned bundles), return page ranges per type.

### 10.2 Extract (one prompt per document type)
System rules to include:
- "Extract only what is printed. If a value is not present or unreadable, return `null`. **Never guess or calculate.**"
- "For every value, return the 1-based page number and the exact short source text."
- "Amounts: return numbers as printed (the Python code converts them). Dates: return as printed."
- "Text may be in English, Hindi or other Indian languages. Return field values in English where it is a translation of a label; keep names as written (transliterate to Latin script too)."
- "Set confidence = low if the text is blurry, handwritten or ambiguous."

Validate with Pydantic. On validation failure, retry once with the error message. If it still fails, retry with `CLAIMLENS_HARD_MODEL`. If that fails too, mark the document as "Could not read" and show it to the user.

### 10.3 Explain
- Input: **only** `RuleResult` (rule name, facts, rupee impact, evidence list) + glossary. **No raw documents.**
- Output (tool schema): `{title, explanation_simple, explanation_detailed, cited_evidence_ids[]}`.
- Instructions: "Explain this finding. Do not add new findings, numbers or citations. Use only the facts and evidence given. Simple version: ≤ 60 words, no jargon, speak to a patient. Detailed version: ≤ 150 words, include the maths and cite as (Hospital Bill, p.3) or (Policy clause 4.2)."
- Python **post-check:** every rupee figure in the text must appear in `facts`, and every citation must be in `evidence`. Otherwise retry once, then fall back to a **template explanation** written in Python (each rule has one). The report never fails because of the explain step.

### 10.4 Cost tracking
Log per job: number of calls, input/output tokens and model used. **No content.** Show the approximate cost per claim on a developer debug page.

---

## 11. API endpoints

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/api/jobs` | Multipart upload of files + consent flag → `{job_id}`. Starts ingest + classify. |
| `GET` | `/api/jobs/{id}` | Status: `stage`, `progress`, `documents[]` (type, pages, status), `errors[]`. |
| `PATCH` | `/api/jobs/{id}/documents/{doc_id}` | Change the document type (re-runs extraction for that doc). |
| `POST` | `/api/jobs/{id}/extract` | Start extraction after types are confirmed. |
| `GET` | `/api/jobs/{id}/extracted` | Key extracted values for the review screen. |
| `PATCH` | `/api/jobs/{id}/fields` | Save user edits `[{path, value}]`. |
| `POST` | `/api/jobs/{id}/run` | Run normalise → rules → payable → explain → report. |
| `GET` | `/api/jobs/{id}/report` | Report JSON. |
| `GET` | `/api/jobs/{id}/report.pdf` | Report PDF. |
| `GET` | `/api/jobs/{id}/pages/{doc_id}/{page}.png` | Rendered page image for the citation viewer. |
| `DELETE` | `/api/jobs/{id}` | Delete everything now. |
| `GET` | `/api/health` | Health check. |

Jobs expire after `JOB_TTL_MINUTES` (default 60). A cleanup task runs every 5 minutes.

---

## 12. Frontend screens

1. **Upload**
   - Drop zone (multi-file), file list with size/type, remove button.
   - Consent checkbox: "I have the right to share these documents. They are processed only to create this report and deleted within 60 minutes."
   - "Check claim" button.
2. **Document types**
   - A card per file: detected type (dropdown to change), page count, thumbnail.
   - A checklist of the 7 document types showing ✓ present / ✗ missing, with a note on which checks will be skipped.
3. **Processing**: step progress (Reading x/y documents → Checking → Explaining).
4. **Review values**
   - Table of key fields grouped by document: value, source (doc, page), confidence badge, edit button.
   - Low-confidence rows are highlighted first. Buttons: "Run checks" / "Skip review".
5. **Report**
   - **Top cards:** Billed · Authorised · Payable (our calculation) · Paid · **Gap**.
   - **Simple / Detailed** toggle.
   - **Discrepancies list**, sorted by ₹ impact descending: severity badge, title, ₹ amount, explanation, citation chips (click → side panel with page image).
   - **Needs a human look** (POSSIBLE results).
   - **How we calculated payable** (Section 9 table).
   - **Checks not performed** (NOT_CHECKED with reasons) and **Checks passed** (collapsed).
   - **Disclaimer:** "ClaimLens is an assistant tool. It does not judge medical necessity or replace your insurer's decision. Verify with your insurer/TPA before acting."
   - Buttons: Download PDF · Delete now · Start new claim.
6. **Design:** mobile-friendly (patients use phones), large readable numbers, ₹ in Indian format, accessible colours (don't rely on colour alone for severity).

---

## 13. Privacy & security (health data, India DPDP Act 2023)

- **No database. No permanent storage.** Files and results live only in `tmp/jobs/{id}` and in memory. They are deleted on "Delete now", on job TTL expiry, and when the server starts (clean any leftovers).
- **Consent** is captured on upload (checkbox, required).
- **Logs:** never log document text, extracted values or names. Log only job ID, stage, timings, error codes and token counts.
- **API key** only in the backend `.env`. The frontend never calls Anthropic directly.
- **Upload checks:** allowed extensions + magic-byte check, size and page limits, no zip/executables.
- **CORS** limited to the frontend origin. Add rate limiting (e.g. `slowapi`) before any public deployment.
- **Third-party processing:** documents are sent to the Anthropic API. Mention this in the consent text. **⚠ Verify** the data-handling and retention terms of the API account used, and any data-residency needs, before real hospital use.
- When hosting is chosen: HTTPS only, the temp folder on encrypted disk, no public bucket storage.

---

## 14. Error handling & edge cases

| Case | Behaviour |
|---|---|
| Password-protected PDF | Ask for the password in the UI; if not given, mark "Cannot open" |
| Corrupt / unsupported file | Reject at upload with a message |
| Blurry / unreadable page | Extract what is possible; mark fields low confidence; list "unreadable pages" in the report |
| Wrong document type uploaded (e.g. an ID card) | Classified as OTHER; ignored by rules; shown in a list |
| One PDF with many documents inside | Classifier returns page ranges; split into virtual documents |
| Several bills (interim + final) | Use the one marked "Final" or with the latest date; record the others; warn the user |
| Missing documents | Rules → NOT_CHECKED; payable engine stops at the missing step |
| Handwritten bills / prescriptions | Supported on a best-effort basis; usually low confidence → review screen |
| Very large claim (> page cap) | Stop with a clear message; suggest uploading only the key documents |
| Claude API error / timeout / rate limit | Retry with exponential back-off (3 tries); then fail that document, not the whole job |
| Policy wording is long (50+ pages) | Chunked extraction focused on limits, co-pay, sub-limits, proportionate clause, deductible |

---

## 15. Testing & quality

1. **Unit tests (rules):** every rule gets PASS / DISCREPANCY / NOT_CHECKED tests using hand-built `NormalisedClaim` objects. No API calls. Target **100% of rules covered**.
2. **Normalisation tests:** dates (`03/04/2024` = 3 April), amounts (`₹1,23,456.50`, `Rs. 1.2 lakh` → flag), names (titles, initials).
3. **Golden claims:** in `samples/golden/<case>/`, keep the documents + `expected.json` (expected discrepancies with rule ID + ₹ impact, ± tolerance).
   - Use the **real samples** you have (anonymised: replace names, numbers and phone numbers).
   - Create **synthetic claims** (aim for 10–15) that cover every rule. A small script can generate bills/letters as PDFs from templates with planted errors, e.g. an extra room day, a non-payable glove charge, a wrong co-pay, a name mismatch, a duplicate line, a photo of a printed bill.
4. **Extraction accuracy:** for golden claims, compare extracted key fields with hand-labelled truth. Target **≥ 95%** on amounts and dates, **≥ 90%** on line items.
5. **Determinism test:** with extraction results cached, running rules 10× must give identical output.
6. **Guardrail test:** the explain step never adds a rupee number or citation not in the facts/evidence.
7. **Manual UAT:** one person from each user group (billing desk, TPA, patient) runs one real claim and gives feedback.

Tip: add a **cache of extraction results** (keyed by file hash + model + prompt version, stored in the dev folder only and disabled in production) so tests and rule development don't re-call the API.

---

## 16. Project folder structure

Code is grouped **by feature** (one folder per pipeline step), and the backend uses the Python **`src/` layout**, so tests run against the installed package. The reasons are recorded in `docs/adr/0001-folder-structure.md`. Branching and PR rules are in `docs/WORKFLOW.md`.

```
ClaimLens/
├── README.md                       # what it is, how to run, BYO API key, disclaimer
├── LICENSE                         # full Apache License 2.0 text (unchanged)
├── NOTICE                          # "ClaimLens — Copyright 2026 Suhani Salan"
├── THIRD_PARTY_LICENSES.md         # generated list of dependency licences
├── CONTRIBUTING.md                 # how to contribute + DCO sign-off rule
├── CODE_OF_CONDUCT.md              # Contributor Covenant
├── SECURITY.md                     # how to report security/privacy issues privately
├── .github/
│   ├── CODEOWNERS                  # project owner reviews every file
│   ├── pull_request_template.md
│   ├── ISSUE_TEMPLATE/             # bug report, feature request
│   └── workflows/                  # CI: tests, lint, licence check, DCO check
├── docs/
│   ├── concept-definition.md
│   ├── developer-handoff.md        # this document
│   ├── WORKFLOW.md                 # branches, PRs, commits: the working agreement
│   └── adr/                        # architecture decision records
├── .pre-commit-config.yaml
├── .gitignore                      # .env, tmp/, samples/real*/, caches
├── docker-compose.yml
├── .env.example
├── backend/
│   ├── pyproject.toml
│   ├── Dockerfile
│   ├── config/
│   │   └── rules.yaml              # tolerances, thresholds, severity bands, deduction order
│   ├── data/
│   │   ├── irdai_non_payable.json  # versioned, with synonyms
│   │   └── gst_rules.json
│   ├── src/
│   │   └── claimlens/
│   │       ├── main.py             # FastAPI app
│   │       ├── cli.py              # run the whole pipeline on a folder → report.json/pdf
│   │       ├── api/                # routes (jobs, pages, report)
│   │       ├── jobs/               # in-memory job store, TTL cleanup
│   │       ├── ingest/             # validation, hashing, PDF/image handling, page rendering
│   │       ├── llm/                # Anthropic client, retries, cost logging
│   │       ├── classify/
│   │       ├── extract/            # prompts + schemas per doc type
│   │       ├── normalise/          # dates, money, names, matching helpers
│   │       ├── rules/              # r01_days.py ... r18_settlement.py + registry.py
│   │       ├── payable/            # deduction engine
│   │       ├── explain/            # prompts, guardrail checks, template fallbacks
│   │       ├── report/             # builder, Jinja2 templates, PDF export
│   │       └── schemas/            # Pydantic models (Section 7)
│   └── tests/                      # mirrors src/claimlens
│       ├── rules/
│       ├── normalise/
│       └── golden/
├── frontend/
│   ├── package.json
│   ├── Dockerfile
│   └── src/
│       ├── pages/                  # Upload, DocTypes, Processing, Review, Report
│       ├── components/
│       └── api/
├── scripts/                        # helpers, e.g. synthetic claim generator
└── samples/
    ├── real_anonymised/            # NEVER commit un-anonymised data
    └── golden/
```

**Because the repo is public:** `samples/real_anonymised/` must stay **out of git** (`.gitignore`), even when anonymised. Only **synthetic** documents go into `samples/golden/`. Real claim documents must never be pushed to a public repository.

---

## 17. Phased roadmap (1 developer, no fixed deadline)

Each phase ends with a short demo to the product owner.

### Phase 0 — Setup & understanding
- Repo, folders, tooling, `.env.example`, Docker skeleton.
- Open-source setup (Section 20): `LICENSE`, `NOTICE`, `CONTRIBUTING.md` (DCO), `CODE_OF_CONDUCT.md`, `SECURITY.md`, `.gitignore`, pre-commit secret scanning, CI licence check. **Do this before the first public push.**
- Study the real samples. Write down the field variations seen.
- Write all Pydantic schemas (Section 7) and `rules.yaml`.
- **Done when:** the project runs (`/api/health`), schemas are reviewed, and the sample documents are catalogued.

### Phase 1 — Ingest, classify, extract (CLI first)
- File validation, PDF/image handling, page rendering.
- Classify + extract for all 7 types with page citations, retries and validation.
- `cli.py samples/case1/` → prints the extracted JSON.
- **Done when:** extraction on the real samples meets the Phase-1 target (≥ 90% key fields), and every value has a page citation.

### Phase 2 — Normalise + core rules + payable engine
- Normalisation layer + matching helpers.
- Rules R01–R04, the payable engine (Section 9), the rule registry, NOT_CHECKED handling.
- **Done when:** unit tests pass, and the CLI prints the core discrepancies + payable for the samples.

### Phase 3 — Remaining rules
- R05–R18, the IRDAI non-payable list JSON, GST rules JSON.
- Synthetic golden claims covering every rule.
- **Done when:** all rule tests and golden tests pass, and the determinism test passes.

### Phase 4 — Explain + report
- Explain prompts, guardrail post-checks, template fallbacks.
- Report JSON, HTML template, PDF export.
- **Done when:** the CLI produces a readable PDF report for every golden claim, and the guardrail test passes.

### Phase 5 — Web app
- FastAPI job endpoints, in-memory store, TTL cleanup.
- React screens (Section 12) with the citation page viewer and Simple/Detailed toggle.
- **Done when:** a non-technical user can upload → review → get the report → download the PDF → delete, on a laptop via docker-compose.

### Phase 6 — Hardening
- Privacy checklist (Section 13), error cases (Section 14), mobile layout, accessibility pass.
- Cost per claim measured. README completed.
- UAT with one user from each group, then fix the top issues.
- **Done when:** all checklists are green and UAT feedback is addressed.

---

## 18. Open questions (decide later, not blocking the MVP)

1. **Hosting:** which cloud, and who pays? (The app is Docker-ready for any choice.)
2. **Output languages:** Hindi or regional-language explanations for patients after the MVP?
3. **API budget:** the acceptable Claude cost per claim. Measure in Phase 6, then pick the default models.
4. **Rule maintenance:** who keeps the IRDAI non-payable list, GST rules and deduction order up to date when regulations change?
5. **After the MVP:** login, saved history, bulk processing for TPAs, insurer-specific policy templates, grievance letter drafts?
6. **Legal review:** disclaimer wording and DPDP compliance before any real hospital or public use.
7. **Interim vs final bills, and reimbursement vs cashless claims:** confirm with users how often each happens, since it changes which documents exist.
8. **Name / trademark:** check that "ClaimLens" isn't already a registered trademark or product name in insurance/health-tech in India before promoting the project. Apache 2.0 does not give others the right to use the project name or logo.
9. **Other AI providers:** should open-source users be able to plug in other AI models later? (Not in the MVP. Keep the `llm/` module behind a small interface so it stays possible.)

---

## 19. Glossary

| Term | Meaning |
|---|---|
| **TPA** | Third Party Administrator. A company that processes claims for the insurer. |
| **Cashless claim** | The hospital is paid directly by the insurer/TPA. |
| **Reimbursement claim** | The patient pays first and claims the money back later. |
| **Pre-authorisation (pre-auth)** | The TPA/insurer's advance approval of an amount for a planned or emergency admission. |
| **Enhancement** | An increase to the pre-auth amount when the bill grows. |
| **Sum insured (SI)** | The maximum the policy pays in a policy year. |
| **Room rent limit** | The maximum room charge per day the policy allows (fixed ₹ or % of SI). |
| **Proportionate deduction** | If you take a room above your limit, other linked charges are also cut in the same ratio. |
| **Sub-limit** | A cap for a specific illness/procedure (e.g. cataract up to ₹40,000). |
| **Co-pay** | The % of the admissible claim the patient must pay themselves. |
| **Deductible** | A fixed amount the patient pays before insurance pays. |
| **Non-payable items** | Items insurers don't pay for (e.g. gloves, admission kits), per the IRDAI list. |
| **IRDAI** | Insurance Regulatory and Development Authority of India, the regulator. |
| **UHID / IP number** | The hospital's patient ID / in-patient admission number. |
| **Settlement letter** | The insurer's final letter showing the approved amount, deductions and payment. |
| **DPDP Act 2023** | India's Digital Personal Data Protection Act. |

---

## 20. Open source & contributions

### 20.1 Licence and ownership
- The project is licensed under the **Apache License 2.0** (`LICENSE`, full text, unchanged).
- Copyright is held by **Suhani Salan** personally. `NOTICE` states this and must ship with any redistribution.

### 20.2 Contributor sign-off (DCO)
- Contributors keep the copyright to their work and license it to the project under Apache 2.0.
- Every commit must carry a `Signed-off-by:` line (`git commit -s`), certifying the [Developer Certificate of Origin 1.1](https://developercertificate.org/). No CLA is needed.
- Details are in `CONTRIBUTING.md`. Add a DCO check to CI in Phase 0 so unsigned pull requests cannot be merged.

### 20.3 Community files
- `CODE_OF_CONDUCT.md`: Contributor Covenant 2.1.
- `SECURITY.md`: security and privacy issues are reported privately via GitHub's **Report a vulnerability** (Security tab), never as public issues.

### 20.4 Keeping private data out of the public repo
- `.gitignore` blocks `.env`, `tmp/`, `samples/real*/` and extraction caches.
- Pre-commit secret scanning (Section 6) blocks API keys and personal data before they are committed.
- Only synthetic documents go into `samples/golden/` (Section 16).

### 20.5 Dependency licence checks
- Only permissive dependencies are allowed (Section 6).
- When dependency versions are pinned, and on every change to them, CI runs `pip-licenses` (backend) and `license-checker` (frontend) and fails on any GPL or AGPL licence.
- `THIRD_PARTY_LICENSES.md` is generated from these tools and updated with each dependency change.
