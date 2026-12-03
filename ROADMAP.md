# ROADMAP — ASA Case Study (PS-1: Invoice Processing, from PDF to decision)

> **For Claude Code.** This file is the single source of truth for the build. Read it fully before writing code.
> Work **phase by phase**. At the end of each phase, run the phase's acceptance checks, fix what fails, then
> `git commit` with a message like `phase-3: extraction pipeline`. Do not start a phase until the previous
> one passes its checks. When a decision isn't covered here, choose the simplest option that keeps the demo
> reliable, and log it in `docs/ASSUMPTIONS.md` (the candidate needs these for the interview).

---

## 0. Context (why this exists)

- Take-home case study for an **AI Solutions Analyst** role at Zamp. One week. Deliverables:
  1. **A working automated process, live and runnable** (a public URL), with an **intuitive UI** that has a
     **live run view** (each stage visible as it executes) and a **dashboard** (history, status, outputs across runs).
  2. **A 5-minute demo video**: happy path plus at least one edge case, narrated.
  3. Later: a **live demo in the interview** (happy path + all prepared edge cases), with no slides.
- Graded on: *does it actually run on real inputs*, *quality of design judgment*, *edge cases handled deliberately*,
  *UI clarity*, and *how clearly it's explained to a non-technical buyer*.
- Hard constraint from the brief: **do not use Zamp or Pace**. Any other tool or model is fine.
- Chosen problem: **PS-1 · Finance/AP: invoice processing.** Reasons (for the candidate to say in the interview):
  it's Zamp's core domain; inputs are fully self-generated, so the live demo has no dependency on scraping the open
  web (PS-3 would); and the decision logic is rich enough to show judgment (matching, tolerances, duplicates, fraud).

## 1. Product in one paragraph

**Matchbook AP** takes a vendor invoice PDF (clean or scanned), extracts its contents with an LLM, validates
it, checks the vendor, detects duplicates, matches it against purchase orders and goods receipts, and produces
one of four decisions with plain-English reasoning and the evidence behind every check:

| Decision | Meaning | Automatic action |
|---|---|---|
| `AUTO_APPROVED` | Everything matches within policy | Generates an ERP posting payload and consumes the PO balance |
| `NEEDS_REVIEW` | A human must judge something specific | Lands in the review queue with *the exact question to answer* and a suggested action |
| `NEEDS_INFO` | The invoice is missing something only the vendor can supply | Drafts an email to the vendor's **on-file** contact listing exactly what's needed |
| `REJECTED` | Must not be paid (confirmed duplicate, blocked vendor, not an invoice) | Records the reason, links to the original if it's a duplicate, drafts a notice |

### The core design principle (repeat it in the video and the interview)
> **The LLM reads, rules decide, the LLM explains.**
> The model is only used where judgment about messy input is needed (extracting fields from arbitrary layouts and
> scans, inferring a missing PO, writing the explanation). Every approve/hold/reject decision comes from
> **deterministic, versioned, unit-tested rules** with configurable thresholds, so every decision is reproducible
> and auditable. The LLM never sees the decision logic and cannot override it.

## 2. Tech stack (fixed — don't relitigate)

| Layer | Choice | Why |
|---|---|---|
| Backend | **Python 3.12, FastAPI, Uvicorn** | Best PDF tooling; async; SSE support |
| DB | **SQLModel**; SQLite locally, **Postgres (Neon free tier)** in prod via `DATABASE_URL` | Dashboard history must survive redeploys |
| PDF | **PyMuPDF (fitz)** for text-layer detection, page rendering, thumbnails; **pdfplumber** as a text fallback | |
| LLM | **Google Gemini API, free tier** (key from Google AI Studio, no card). Model from env `LLM_MODEL`, a current **Flash** model. PDFs sent as native inline document parts; structured output via **`response_schema` / JSON mode**. Optional fallback: **Groq free tier** with a vision model, sent rendered page images. Full details in §2a | Zero cost; handles text and scanned PDFs on one path |
| Fuzzy matching | **rapidfuzz** | Vendor names, invoice-number similarity |
| Money | Python `Decimal` everywhere, never float; round with `ROUND_HALF_UP` to 2dp | |
| Frontend | **React + Vite + TypeScript + Tailwind + shadcn/ui**, **TanStack Query**, **react-pdf** for preview, **lucide-react** icons, **recharts** for dashboard charts | |
| Live updates | **Server-Sent Events** (`/api/runs/{id}/events`) | Simpler than websockets; one-way is all we need |
| Test data | **reportlab** (invoice PDFs), **Pillow + numpy** (fake scans: rotation, blur, noise, JPEG artefacts) | |
| Tests | **pytest** (+ `pytest-asyncio`), **Playwright** for one e2e smoke test | |
| Deploy | **One Docker image** (FastAPI serves the built frontend from `/`) on **Render** (or Railway/Fly) | One URL to submit |

## 2a. Zero-cost constraint: free API keys only

**Every external service must be usable on a free tier with no credit card.** Do not add a dependency that needs
paid credits. The full cost list:

| Need | Free option | Notes |
|---|---|---|
| LLM (extraction + explanation) | **Gemini API free tier** via Google AI Studio key (`GEMINI_API_KEY`) | Primary. Use a **Flash or Flash-Lite** model; Pro models are generally not on the free tier. **Model IDs change often:** don't hard-code one from memory. Read `LLM_MODEL` from env, and at the start of Phase 2 ask the candidate to copy the exact current model ID from AI Studio (or list models with the SDK `client.models.list()` and pick a Flash model that supports PDF/image input). |
| LLM fallback | **Groq free tier** (`GROQ_API_KEY`), a vision-capable model, ID from env `GROQ_MODEL` | Optional. Groq has no native PDF input: render pages to PNG with PyMuPDF (150 dpi, at most 3 pages) and send them as images. Use only if Gemini returns 429 or 5xx. |
| Database | **Neon Postgres free tier** | Already free |
| Hosting | **Render free web service** | Sleeps when idle, see Phase 6 |
| OCR | Not needed: the vision model reads scans | Don't add Tesseract unless the stretch goal below is reached |

**Rules that follow from free-tier limits** (requests per minute and per day are low, and limits are per project
and per model; 429 errors are normal):
- **`llm/` provider layer:** `LLMProvider` interface with `extract(pdf_bytes, page_images, schema) -> dict` and
  `explain(prompt) -> str`, implemented by `GeminiProvider` and `GroqProvider`. Env `LLM_PROVIDER=gemini|groq`,
  plus `LLM_FALLBACK=groq|none`. The pipeline never imports an SDK directly.
- **One extraction call per invoice.** Extraction and classification share a single call; never call per field.
- **Explanation uses the LLM only if quota allows.** Otherwise, and by default when `EXPLAIN_MODE=template`,
  build the explanation from the rule messages with a template. Default `EXPLAIN_MODE=llm_then_template`.
- **Retry on 429** with exponential backoff that honours any retry delay the API returns (max 3 tries, max ~40 s
  total), then fall back to the next provider, then to `NEEDS_REVIEW / SYSTEM_ERROR` with the message
  "Extraction service busy, try again in a minute".
- **The extraction cache (§8) matters even more.** All golden tests and CI run in `cache` mode and **must never
  call an API**. Populate the cache once, with a script `make cache` that runs every demo PDF live, sleeping
  between calls to stay under the per-minute limit, and commits the results.
- **Show quota health** on the About page: calls today, recent 429 count, active provider.
- **Data note:** on Gemini's free tier, Google may use prompts to improve its products. That's acceptable here
  because all invoices are synthetic, but log it in `docs/ASSUMPTIONS.md` and mention it in the interview: for a
  real client you would use a paid tier (or a private deployment) so invoice data isn't used for training.
- Stretch only: a fully offline path (PyMuPDF text + Tesseract OCR + regex extraction) for when every API is down.

## 3. Repository layout

```
matchbook-ap/
├── ROADMAP.md                  ← this file
├── CLAUDE.md                   ← short rules for Claude Code (create in Phase 0, see §13)
├── README.md
├── docs/
│   ├── ASSUMPTIONS.md          ← every assumption, one line each, with rationale
│   ├── PROCESS_MAP.md          ← mermaid flowchart of the pipeline + decision precedence
│   ├── EDGE_CASES.md           ← each edge case: scenario, why it's realistic, expected behaviour, how it's handled
│   ├── DEMO_SCRIPT.md          ← exact run order for video + interview, with talking points
│   └── INTERVIEW_PREP.md       ← likely questions and crisp answers
├── backend/
│   ├── app/
│   │   ├── main.py             ← FastAPI app, routers, static file serving
│   │   ├── config.py           ← settings (pydantic-settings) + loads policy.yaml
│   │   ├── policy.yaml         ← all thresholds and switches (see §6)
│   │   ├── db.py, models.py    ← SQLModel tables (see §5)
│   │   ├── seed.py             ← loads seed data; `reset_demo()` wipes runs + restores masters
│   │   ├── events.py           ← per-run asyncio event bus → SSE
│   │   ├── pipeline/
│   │   │   ├── runner.py       ← orchestrates stages, persists each step, emits events
│   │   │   ├── intake.py
│   │   │   ├── read_document.py
│   │   │   ├── extract.py      ← LLM extraction (+ cache, see §8)
│   │   │   ├── normalize.py
│   │   │   ├── validate.py     ← arithmetic, required fields, GST rules
│   │   │   ├── vendor.py
│   │   │   ├── duplicates.py
│   │   │   ├── matching.py     ← PO/GRN 2-way & 3-way, PO inference, cumulative billing
│   │   │   ├── decide.py       ← pure function: rule results → decision
│   │   │   └── explain.py      ← LLM explanation + vendor email drafts (+ template fallback)
│   │   ├── rules/              ← one small module per rule family; each rule has an ID like `R-DUP-02`
│   │   ├── gstin.py            ← GSTIN format + checksum validation
│   │   └── routers/            ← runs.py, review.py, masters.py, demo.py, stats.py
│   └── tests/
├── data/
│   ├── seed/                   ← vendors.json, purchase_orders.json, grns.json, buyer.json
│   ├── generators/             ← make_invoices.py, make_scans.py
│   ├── invoices/               ← generated demo PDFs (committed)
│   └── llm_cache/              ← cached extraction responses keyed by file SHA-256 (committed)
├── frontend/
└── Dockerfile, render.yaml, Makefile, .env.example
```

## 4. The pipeline (the stages the live run view shows)

Each stage writes a `run_step` row (status, timings, input summary, output JSON, notes) and emits SSE events
`step_started` / `step_completed` / `step_failed`, then `run_completed` at the end. A stage failure never crashes
the run: it produces a `NEEDS_REVIEW` decision with reason `SYSTEM_ERROR` and the error is shown in the UI.

| # | Stage (UI label) | What it does | Key output |
|---|---|---|---|
| 1 | **Receive** | Accept upload (≤10 MB, PDF only, magic-byte check), SHA-256 hash, page count, store file | `file_hash`, `pages` |
| 2 | **Read document** | Detect text layer (chars per page via PyMuPDF). Classify as `text_pdf` / `scanned` / `mixed`. Render page thumbnails | `doc_kind`, thumbnails |
| 3 | **Extract** | LLM extraction to the schema in §7. Returns per-field `confidence` (0–1) and `evidence` (verbatim snippet + page). Also classifies `document_type` | `extraction` JSON |
| 4 | **Validate** | Normalise (dates → ISO, amounts → Decimal, invoice no. → normalised key, GSTIN uppercase). Required fields present? Line maths (qty × rate = amount), Σ lines = subtotal, subtotal + tax = total (±₹1 rounding). GST checks (see §6). Low-confidence fields flagged | rule results |
| 5 | **Vendor check** | Match to vendor master: GSTIN exact → name fuzzy (≥90) → alias. Vendor status (approved/blocked). **Bank account on invoice vs on file** | `vendor_id`, rule results |
| 6 | **Duplicate check** | Exact file hash; exact (vendor, normalised invoice no.); fuzzy: same vendor + total within ₹1 + date within 30 days + invoice-no similarity ≥85 | rule results, `duplicate_of` |
| 7 | **PO & receipt match** | Explicit PO ref → load it. No ref → **infer** from the vendor's open POs (score on amount, line descriptions, dates). Line-level match: description (fuzzy), unit price (tolerance), qty ≤ received qty (GRN) for goods; services do 2-way only. **Cumulative billing**: previously billed + this invoice ≤ PO total + tolerance | match result, rule results |
| 8 | **Decide** | Pure function over all rule results → decision + ordered reason codes (precedence in §6) | `decision` |
| 9 | **Explain & act** | LLM writes a 2–4 sentence plain-English summary **from the rule results only**, plus a vendor email draft when relevant. On approval: create the ERP posting JSON and write a `po_consumption` row | summary, email, payload |

## 5. Data model (SQLModel)

- `Buyer` (single row): legal name **Acme Foods Pvt Ltd**, GSTIN with state code `06` (Haryana), address.
- `Vendor`: id, legal_name, aliases (JSON list), gstin, pan, state_code, bank_account_no, ifsc, contact_email,
  status (`approved` | `blocked` | `pending`), payment_terms_days, category (`goods` | `services`).
- `PurchaseOrder`: po_number, vendor_id, issue_date, currency (`INR`), subtotal, tax_total, total, status (`open` | `closed`),
  category. `POLine`: po_number, line_no, sku, description, qty, unit, unit_price, gst_rate.
- `GoodsReceipt` (GRN): grn_id, po_number, line_no, qty_received, received_date.
- `Run`: id, file_name, file_hash, stored_path, doc_kind, status (`queued` | `running` | `completed` | `failed`),
  decision, reason_codes (JSON), summary, started_at, finished_at, duration_ms, source (`upload` | `demo` | `api` | `email`).
- `RunStep`: run_id, stage, order, status, started_at, finished_at, output (JSON), notes.
- `RuleResult`: run_id, rule_id, stage, outcome (`pass` | `warn` | `fail`), severity (`info` | `low` | `high` | `critical`),
  message (plain English), evidence (JSON).
- `Invoice`: run_id, vendor_id, invoice_number, invoice_number_norm, invoice_date, po_number (explicit or inferred),
  po_inferred (bool), subtotal, tax_total, total, currency, extraction (JSON).
- `POConsumption`: po_number, run_id, amount, created_at (this makes split invoices work).
- `Review`: run_id, reviewer_name, action (`approve` | `reject` | `request_info`), note, created_at. An override
  changes the run's final decision but **keeps the original machine decision visible** (both are shown).
- `Draft`: run_id, kind (`vendor_email` | `erp_payload`), to, subject, body/JSON.

## 6. Business rules and policy (`policy.yaml`, every number configurable)

```yaml
tolerances:
  unit_price_pct: 2.0          # line unit price may differ from PO by ≤2%...
  unit_price_abs_inr: 500      # ...or ≤₹500, whichever is LOWER
  total_rounding_inr: 1.0      # arithmetic checks allow ₹1 rounding
  po_overbill_pct: 1.0         # cumulative billed may exceed PO total by ≤1%
duplicates:
  window_days: 30
  invoice_no_similarity: 85
extraction:
  min_field_confidence: 0.80   # below this on a critical field → NEEDS_REVIEW (field highlighted)
approval:
  require_po: true             # no PO at all → NEEDS_REVIEW (never auto-approve PO-less spend)
  auto_approve_inferred_po: false   # inferred PO is suggested, a human confirms with one click
  auto_approve_ceiling_inr: 500000  # invoices above ₹5,00,000 always need a human, even if perfect
critical_fields: [vendor_name, invoice_number, invoice_date, total]
```

**GST checks (they make the build feel real for an Indian AP context):**
- GSTIN: 15 chars, regex `^\d{2}[A-Z]{5}\d{4}[A-Z][1-9A-Z]Z[0-9A-Z]$`, **plus the mod-36 checksum** on the 15th char.
  The test-data generator must produce *valid* checksums (reuse `gstin.py`).
- Vendor state code (GSTIN chars 1–2) == buyer state code → expect **CGST + SGST** (split equally); otherwise expect **IGST**.
  The wrong tax type is a `fail` (high).
- Tax amount ≈ Σ(line taxable value × gst_rate) within the rounding tolerance.
- Invoice GSTIN must equal the vendor master GSTIN.

**Decision precedence (implement exactly; first match wins, but all reasons are listed):**
1. `REJECTED`: confirmed duplicate (exact hash or exact vendor+number, or fuzzy with all signals) · vendor `blocked` ·
   `document_type` is not a tax invoice (quotation, proforma, statement, credit note → treat credit notes as out of scope).
2. `NEEDS_REVIEW` (**critical risk**, flagged red): bank details differ from master · invoice GSTIN ≠ master GSTIN ·
   unknown vendor.
3. `NEEDS_INFO`: a critical field is *absent* (not just low confidence) → vendor email lists exactly what's missing.
4. `NEEDS_REVIEW`: low-confidence critical field · arithmetic or GST failure · no PO · inferred PO · price/qty outside
   tolerance · cumulative over-billing · possible (not confirmed) duplicate · above the auto-approve ceiling · system error.
5. `AUTO_APPROVED`: everything else. Warnings (e.g. a ₹3 rounding difference, a price variance within tolerance)
   are shown as notes on the approval.

Every `NEEDS_REVIEW` must carry a **`review_question`** (e.g. *"Invoice bills ₹48,200 but only ₹31,000 remains on
PO-4520. Approve the full amount, approve ₹31,000 only, or reject?"*) and a **`suggested_action`**. This is what
makes the review queue fast for a human, so treat it as a first-class output.

## 7. Extraction schema (the LLM's structured JSON output)

```json
{
  "document_type": "tax_invoice | proforma | quotation | credit_note | statement | other",
  "vendor": {"name": "", "gstin": "", "address": "", "email": "", "phone": ""},
  "bill_to": {"name": "", "gstin": ""},
  "invoice_number": "", "invoice_date": "YYYY-MM-DD", "due_date": "",
  "po_reference": "",            // empty string if none present; never guess
  "currency": "INR",
  "line_items": [{"description": "", "hsn_sac": "", "qty": 0, "unit": "", "unit_price": 0, "amount": 0, "gst_rate": 0}],
  "subtotal": 0, "cgst": 0, "sgst": 0, "igst": 0, "tax_total": 0, "total": 0,
  "bank": {"account_no": "", "ifsc": "", "account_name": ""},
  "notes_on_invoice": "",       // free text such as "Please note our new bank details"
  "field_meta": {"<field_path>": {"confidence": 0.0, "evidence": "verbatim text", "page": 1}}
}
```

Prompt rules (put them in the system prompt):
- Extract only what's on the page. If a field is absent, return an empty string or `null` and confidence 1.0 *that it
  is absent*. **Never infer a PO number, invoice number or date.**
- Bundled line items stay bundled; don't invent a breakdown.
- Numbers as plain decimals without commas (Indian `1,23,456.00` → `123456.00`).
- Validate the response against a Pydantic model. On a schema failure, retry once with the validation error appended;
  then fail the stage gracefully.

## 8. Demo reliability (non-negotiable; a demo that breaks live is hard to recover from)

- **Extraction cache:** `data/llm_cache/{sha256}.json`. `EXTRACTION_MODE=live|cache|cache_then_live` (default
  `cache_then_live`). Demo PDFs are pre-cached and committed, so the live demo works even if the API is slow or down,
  while *new* uploads always run live. The run view shows a small badge: `live model call` or `cached extraction`.
  Be transparent about this; it's a good engineering answer, not a trick.
- Explanation step: if the LLM fails, fall back to a **template-based explanation** built from the rule messages.
- LLM timeout of 60 s; retries, 429 handling and provider fallback as in §2a.
- **Keep demo runs on the cache.** Free-tier quotas can run out mid-interview. Demo scenario buttons use the cache;
  for the "upload a fresh invoice" moment, check the quota-health panel first.
- **`POST /api/demo/reset`** plus a "Reset demo data" button: wipes runs, consumption, reviews and drafts; restores
  the seed masters. Order-dependent scenarios (the split invoice, the duplicate) need this.
- **No fake delays.** Stage timings shown in the UI are real.
- Simple access gate so strangers can't burn API credit: env `APP_PASSCODE`; the frontend asks for it once and stores
  it in localStorage; the backend checks the `X-Passcode` header. Share the passcode with the hiring coordinator
  alongside the link. Rate-limit uploads (e.g. 20/hour per IP).

## 9. Test data (Phase 1 generates it; all of it is committed)

**Vendors** (all GSTINs valid with correct checksums; the buyer is in Haryana, state 06):

| ID | Vendor | State | Category | Used for |
|---|---|---|---|---|
| V001 | Shree Ganesh Packaging Pvt Ltd | Maharashtra (27) → IGST | goods | Happy path; near-duplicate |
| V002 | Nimbus Cloud Services LLP | Karnataka (29) → IGST | services | Happy path #2 (2-way, no GRN) |
| V003 | Kaveri Office Supplies | Tamil Nadu (33) → IGST | goods | Scanned, no PO reference |
| V004 | Apex Freight & Logistics | Haryana (06) → CGST+SGST | services | Split invoices against one PO |
| V005 | Orion Electricals | Delhi (07) → IGST | goods | Changed bank details |
| V006 | Metro Print House | Haryana (06) | goods | **blocked** vendor |

**POs/GRNs:** about 8 POs (some closed, some with several open POs per vendor, so PO inference has real candidates
to choose between), with GRNs for the goods POs. One GRN is deliberately *partial* (received 80 of 100 units).

**Invoice generator** (`make_invoices.py`): at least **4 visually different templates** (different fonts, layouts,
table styles, logo blocks, label wording such as "Invoice No." / "Bill #" / "Tax Invoice No"), Indian number
formatting, amounts in words, HSN/SAC codes, bank block, and terms. **`make_scans.py`** turns chosen PDFs into
image-only PDFs: 150 dpi, slight rotation (0.5–2°), Gaussian noise, slight blur, JPEG quality around 60, an optional
stamp or handwritten-looking tick.

**Scenario files** (`data/invoices/`, prefixed with run order):

| File | Scenario | Expected decision |
|---|---|---|
| `01_happy_shree_ganesh_PO4501.pdf` | Clean text PDF, explicit PO, 3 lines match PO and GRN, IGST 18% | `AUTO_APPROVED` |
| `02_happy_nimbus_saas_PO4510.pdf` | Services invoice, 2-way match, different template | `AUTO_APPROVED` |
| `03_ec1a_apex_split_1of2_PO4520.pdf` | Bills 60% of PO-4520 | `AUTO_APPROVED` (shows "₹X of ₹Y PO consumed") |
| `04_ec1b_apex_split_2of2_PO4520.pdf` | Bills 55% more → cumulative 115% | `NEEDS_REVIEW`: over-billing, with the exact overage and a "partial approval" suggestion |
| `05_ec2_kaveri_scanned_no_po.pdf` | Scanned, skewed, **no PO ref**, one bundled line "Office stationery as per order"; vendor has 3 open POs, one fits | `NEEDS_REVIEW`: suggests PO-4533 with a match score and its reasons; one-click confirm |
| `06_ec3_shree_ganesh_resent_scan.pdf` | Same invoice as 01, re-scanned, number written `SGP-26-27-142` instead of `SGP/26-27/0142` | `REJECTED`: duplicate of run #1 (hash differs, so caught by the fuzzy rule) |
| `07_ec4_orion_new_bank.pdf` | Everything matches, but the bank account differs from master, with the note "Kindly update our new bank details" | `NEEDS_REVIEW` **critical**: possible payment fraud; payment blocked; draft asks the *on-file* contact to verify by phone |
| `08_extra_missing_invoice_no.pdf` | No invoice number or date | `NEEDS_INFO`: vendor email listing the two fields |
| `09_extra_wrong_tax_type.pdf` | Haryana vendor charging IGST instead of CGST+SGST | `NEEDS_REVIEW` |
| `10_extra_blocked_vendor.pdf` | Metro Print House | `REJECTED` |
| `11_extra_proforma.pdf` | Labelled "Proforma Invoice" | `REJECTED`: not a tax invoice |
| `12_extra_price_variance_ok.pdf` | Unit price ₹0.40 above PO (within tolerance) | `AUTO_APPROVED` with a note |

**Headline edge cases for the video and interview: EC1–EC4.** Files 08–12 are the "also handled" set to mention
briefly or run if asked. `docs/EDGE_CASES.md` should explain *why each is realistic*:
- EC1 split billing: freight and logistics vendors bill per shipment against a blanket PO; over-billing across
  invoices is invisible if you only check one invoice at a time.
- EC2 scanned with no PO: small vendors send phone-scanned paper invoices and rarely quote PO numbers.
- EC3 resent duplicate: vendors chase late payments by resending, and duplicate payment is one of the most common
  AP losses.
- EC4 bank change: business-email-compromise fraud. The classic attack is a legitimate-looking invoice with
  "updated" bank details.

## 10. API

```
POST   /api/runs                    multipart file(s) → [{run_id}]   (several files = several queued runs)
POST   /api/runs/demo/{scenario}    start a run from a committed demo file
GET    /api/runs?status=&decision=&vendor=&q=&page=   list (dashboard table)
GET    /api/runs/{id}               full detail: steps, rule results, invoice, match, decision, drafts, reviews
GET    /api/runs/{id}/events        SSE stream (replays persisted steps first, then live)
GET    /api/runs/{id}/file          original PDF
POST   /api/runs/{id}/review        {action, note, reviewer_name, confirmed_po?}
GET    /api/review-queue            NEEDS_REVIEW + NEEDS_INFO, ordered by severity then age
GET    /api/stats                   KPI tiles + chart series
GET    /api/masters/{vendors|pos|grns}   read-only views (plus PO consumed/remaining)
POST   /api/demo/reset
GET    /api/health
```

## 11. UI (graded, so take care with it)

Design direction: a calm, professional finance tool. Neutral greys, one accent colour, and status colours used
**only** for decisions (green approved, amber review, blue needs-info, red rejected). Tabular numerals for money,
₹ with Indian digit grouping (`Intl.NumberFormat('en-IN')`). Desktop-first, but it must not break at laptop widths.

**Pages:**
1. **Process invoice** (`/new`): drag-and-drop upload (multi-file), plus a **"Demo scenarios" panel** listing the
   committed files with their one-line descriptions and a Run button each. Submitting navigates to the live run view.
2. **Live run view** (`/runs/:id`), the centrepiece:
   - Left: a **vertical stepper of the 9 stages**. Each has an idle / spinner / ✓ / ⚠ / ✕ state, its duration,
     and a one-line result ("Matched vendor V001 by GSTIN", "3/3 lines within tolerance"). Clicking a stage expands
     its detail (the rules that ran, their outcome and evidence).
   - Right: a **PDF preview** (react-pdf) with an "Extracted fields" tab. That tab shows a field table with value,
     confidence bar and evidence snippet; low-confidence fields are highlighted amber.
   - Top: once decided, a **decision banner** with the decision, plain-English summary, reason chips (rule IDs with
     tooltips), and actions: view drafted email (copy button), view ERP payload, open in review.
   - Updates live via SSE; a page refresh mid-run must rehydrate correctly.
3. **Dashboard** (`/`):
   - KPI tiles: invoices processed, auto-approval rate, in review, value processed (₹), value held (₹), median processing time.
   - Charts: decisions over time (stacked bar by day); top hold reasons (horizontal bar).
   - Runs table: time, file, vendor, invoice no., amount, decision badge, top reason, duration. Filters and search;
     a row click opens the run.
4. **Review queue** (`/review`): cards sorted by severity, each with the `review_question`, key evidence, and
   one-click actions (Approve / Reject / Request info / Confirm suggested PO) plus a required note. After the action,
   the run shows "Machine decision: NEEDS_REVIEW → Human decision: APPROVED by <reviewer> — note".
5. **Reference data** (`/data`): vendors, POs (with consumed/remaining bars), GRNs. Read-only, plus the **Reset demo data** button.
6. **How it works** (`/about`): the process map (render the mermaid diagram from `docs/PROCESS_MAP.md`), the
   "LLM reads, rules decide, LLM explains" principle, the policy thresholds (read from the API), and a short
   assumptions list. This lets the interviewer self-serve.

## 12. Phased build plan

Target: Days 2–6 for the build, Day 7 for the video and submission. Each phase lists **acceptance checks** that
Claude Code must run before committing.

### Phase 0: Scaffold (½ day)
- Create the repo layout from §3, `CLAUDE.md` (§13), `.env.example` (`LLM_PROVIDER`, `LLM_FALLBACK`,
  `GEMINI_API_KEY`, `LLM_MODEL`, `GROQ_API_KEY`, `GROQ_MODEL`, `EXPLAIN_MODE`, `DATABASE_URL`, `EXTRACTION_MODE`,
  `APP_PASSCODE`), `Makefile` (`make dev`, `make test`, `make seed`, `make data`, `make cache`, `make build`),
  FastAPI hello-world, Vite app, a dev proxy, and Docker multi-stage build.
- Write `docs/PROCESS_MAP.md` (mermaid flowchart of §4 + the decision precedence of §6) **before** any pipeline code.
- ✅ `make dev` serves the frontend and `/api/health` returns 200. `docker build` succeeds.

### Phase 1: Data and seed (½ day)
- `gstin.py` with checksum + tests (known-valid and known-invalid examples).
- Seed JSON per §9, `seed.py`, `reset_demo()`.
- `make_invoices.py` (4+ templates) and `make_scans.py`; generate all 12 scenario PDFs. Write a
  `data/invoices/MANIFEST.json` mapping each file to scenario, description and expected decision.
- ✅ Open every PDF to check it (render page 1 to PNG and inspect it). Scanned files have no text layer
  (PyMuPDF char count ≈ 0). Every GSTIN in the seed passes validation. Every invoice's maths is internally consistent,
  except where the scenario deliberately breaks it.

### Phase 2: Pipeline skeleton plus live view, happy path only (1 day)
- `runner.py` with all 9 stages wired (temporary stubs are fine), persistence of `RunStep`, the event bus and the SSE endpoint.
- Build the `llm/` provider layer from §2a first (Gemini; add Groq once Gemini works).
- Real implementations of: Receive, Read document, Extract (live LLM + cache), Validate (arithmetic + required fields),
  Vendor (GSTIN/name match), PO match (explicit PO, line-level, 2-way/3-way), Decide, Explain.
- Frontend: Process page, Live run view (stepper + PDF + fields + decision banner), a basic runs list.
- ✅ Scenarios 01 and 02 run end-to-end from the UI and reach `AUTO_APPROVED`, with stages animating live.
  Refreshing mid-run rehydrates. Run them again with `EXTRACTION_MODE=cache` and they work offline.

### Phase 3: Rules engine complete plus edge cases (1–1½ days)
- Implement every rule in §6 as a small function returning a `RuleResult`, with IDs such as `R-VAL-01` (line maths),
  `R-GST-02` (tax type), `R-VEN-03` (bank mismatch), `R-DUP-02` (fuzzy duplicate), `R-PO-04` (cumulative overbill),
  `R-PO-05` (inferred PO). Keep a `RULES.md` table (ID, what it checks, severity, why it matters).
- PO inference: score each open PO for the vendor using amount closeness (weight 0.5), line-description similarity
  (0.3) and date sanity (PO issued before the invoice, 0.2). Suggest the top candidate if score ≥ 0.75 **and** it beats
  the runner-up by ≥ 0.15; otherwise list the candidates for the human.
- Cumulative billing via `POConsumption`. Consumption is written only on approval (auto or human).
- `decide.py` as a pure function; `review_question` and `suggested_action` generation.
- Vendor email drafts (NEEDS_INFO, REJECTED, bank-verification) addressed to the **master** contact email, never
  the one printed on the invoice. Say why in the UI tooltip.
- ✅ **Golden tests:** for every file in `MANIFEST.json`, run the pipeline in cache mode (with the order-dependent
  ones run in sequence after a reset) and assert the expected decision and reason codes. Plus unit tests for every
  rule, including boundaries (exactly at tolerance, ₹1 over, and so on). All green.

### Phase 4: Dashboard, review queue, reference data, about page (1 day)
- `/api/stats`, dashboard tiles and charts, the filterable runs table.
- Review queue with actions, plus override display on the run page.
- Reference-data page with PO consumed/remaining bars and the Reset button.
- About page.
- ✅ Run all 12 scenarios after a reset; the dashboard numbers reconcile with the runs table (write a test for
  `/api/stats` against a fixed set of runs). Review actions persist and update the PO balance.

### Phase 5: Hardening (½ day)
- Garbage inputs: a non-PDF renamed `.pdf`, an encrypted PDF, a 0-byte file, a 40-page PDF (cap at the first 5 pages;
  log it), a non-invoice PDF such as a random article. Each must end in a sensible decision or a clean error, never a 500.
- LLM failure paths: use an invalid API key and confirm cache mode still works and live mode fails gracefully into
  `NEEDS_REVIEW / SYSTEM_ERROR`. Simulate a 429 (mock the provider) and confirm backoff, then Groq fallback,
  then the graceful error. Confirm the explanation template fallback produces a readable summary.
- Passcode gate and rate limit. Structured logging.
- Playwright smoke test: reset → run scenario 01 → expect the AUTO_APPROVED banner → run 07 → expect the critical flag.
- ✅ `make test` is all green (pytest + Playwright).

### Phase 6: Deploy (½ day)
- Neon Postgres database; Render web service from the Dockerfile (`render.yaml`); env vars set; seed on first boot
  if empty. Health check path `/api/health`.
- Run the full demo sequence against **the production URL**, twice, with a reset in between.
- Note: a free Render instance sleeps when idle and cold-starts in about 30–60 s. **Before the interview (and before
  recording), open the URL to wake it.** Alternatively use a paid starter instance for the week. Mention this in the README.
- ✅ The public URL works from a fresh browser and an incognito window; the passcode gate works; all scenarios
  produce their expected decisions in production.

### Phase 7: Docs and demo prep (½ day; Claude Code drafts, the candidate edits in his own voice)
- `README.md`: what it is, a 30-second architecture summary, how to run locally, how to run the demo, the URL and passcode.
- `docs/ASSUMPTIONS.md` (keep it current throughout; seed it with: Indian GST context; INR only; buyer is a single
  entity; credit notes out of scope; PO required by policy; email ingestion simulated by upload/API; GRN dataset
  stands in for a receiving system; tolerances chosen as typical AP defaults and configurable).
- `docs/DEMO_SCRIPT.md` and `docs/INTERVIEW_PREP.md` per §14 and §15.
- ✅ A newcomer can follow the README to run it locally in under 10 minutes.

### Phase 8: Stretch goals (only if everything above is done and deployed)
In priority order:
1. **Email intake**: a dedicated inbox polled over IMAP (or an inbound-email webhook from Postmark/Mailgun) that creates
   runs from PDF attachments, with `source=email` shown in the dashboard. This matches the brief's "all by email" detail.
2. **Evidence highlighting**: for text PDFs, locate the evidence snippet with PyMuPDF `search_for` and draw a highlight
   box on the preview when a field is hovered.
3. **Batch run view**: drop 10 invoices at once and watch the queue drain.
4. **Policy editor** in the UI (edit tolerances, re-run a past invoice under the new policy, and show the diff in decisions).

## 13. `CLAUDE.md` (create this in Phase 0, verbatim)

```markdown
# Rules for this repo
- ROADMAP.md is the spec. Follow its phases in order; run each phase's acceptance checks before committing.
- Money is Decimal, never float. Every amount displayed uses en-IN formatting with ₹.
- The LLM never makes decisions. decide.py is a pure, unit-tested function of rule results.
- Every rule has a stable ID, a plain-English message and evidence. No silent failures: a stage error becomes
  NEEDS_REVIEW/SYSTEM_ERROR, never a crash.
- Don't break the demo: after any pipeline change, run the golden tests (`make test`).
- Log every assumption in docs/ASSUMPTIONS.md as one line with a reason.
- Never commit secrets. .env is gitignored; .env.example lists the variables.
- Free tiers only: never add a service that needs paid credits or a card. Tests never call a live API (cache mode).
- Never hard-code an LLM model ID; read it from env.
- Keep the UI copy non-technical: write for an AP manager, not an engineer.
```

## 14. Demo video script (5:00 max): goes in `docs/DEMO_SCRIPT.md`

Before recording: wake the prod URL, **Reset demo data**, have the dashboard open, close other tabs, and turn off notifications.

| Time | Show | Say (gist) |
|---|---|---|
| 0:00–0:30 | Dashboard (empty) | Who the user is (an AP clerk processing hundreds of PDFs a month), and what goes wrong (Friday-afternoon mistakes, duplicates, fraud). |
| 0:30–1:00 | About page → process map | The 9 stages; *"the LLM reads, rules decide, the LLM explains"*, and why that matters for auditability. |
| 1:00–2:00 | Run **01** (happy path) live | Narrate the stages as they light up. Open the extracted fields (confidence and evidence), the 3-way match, the decision and the ERP payload. |
| 2:00–2:50 | Run **07** (bank change) | Everything matches, yet it's held as critical. Explain BEC fraud and why the verification email goes to the on-file contact, not the invoice's. |
| 2:50–3:50 | Run **03** then **04** (split billing) | The first is approved and consumes 60% of the PO; the second is caught at 115%. Show the review question with the exact overage, then approve partially in the review queue. |
| 3:50–4:30 | Run **06** (resent scan), quick | File hash differs and the number is formatted differently, but the fuzzy rule catches it and links to the original run. |
| 4:30–5:00 | Dashboard (now populated) | KPIs and hold reasons. One line on limitations and what's next (email intake, learning vendor-specific layouts, ERP integration). |

The interview live demo uses the same order and adds **05** (scanned, no PO → suggested PO, confirmed with one
click) and any of 08–12 on request. Rehearse the full sequence at least 3 times on the prod URL.

## 15. Interview prep: `docs/INTERVIEW_PREP.md` (Claude Code drafts the answers from the actual implementation)

Questions to prepare crisp, 30-second answers for:
1. Why PS-1? Why this stack?
2. Why not let the LLM decide? What happens when extraction is wrong? (Confidence thresholds, evidence, arithmetic
   cross-checks catch most misreads: a misread total fails Σ lines + tax = total.)
3. How did you pick the tolerances? What would you change for a real client? (Per-vendor and per-category tolerances,
   learned from historical approvals.)
4. Why is an inferred PO not auto-approved? (Control design: PO-less spend is a classic leakage point; one click is cheap.)
5. How does duplicate detection avoid false positives? (Several signals must agree; a "possible duplicate" is held,
   not rejected.)
6. What does it cost per invoice and how fast is it? (Measure it: log tokens per run and show the average on the About page.
   The build runs at ₹0 on free tiers; give the paid-tier cost per invoice from measured tokens, and say why a real
   client needs a paid tier: higher limits, and invoice data not used for training.)
7. How would this scale to 10,000 invoices a month? (Queue workers, a vendor-template cache, batch API, human-review SLAs.)
8. What's the cached-extraction badge? (Demo reliability; new uploads always run live, so offer to run one of theirs.)
9. What would you build next, and what did you deliberately leave out?
10. How would you explain this to a CFO in one sentence?

**Tip for the interview:** keep a spare, *never-seen* invoice PDF ready (or let them upload one) to prove it isn't
only tuned to the demo files. Run it live.

## 16. Day 1 email to the hiring coordinator

**Subject:** `ASA Case Study — [Your Name] — PS-1`

> Hi [Name],
> I'd like to take on PS-1 (Invoice processing — from PDF to decision). I'll submit the live process link and the
> demo video by [Day 7 date].
> Thanks,
> [Your Name]

## 17. Definition of done (final checklist before submitting)

- [ ] Public URL live; passcode shared; works in incognito; cold start handled.
- [ ] All 12 scenarios produce their expected decisions in production, after a reset, in the scripted order.
- [ ] A fresh, unseen invoice uploaded live gets a sensible result.
- [ ] Live run view animates all 9 stages from real execution; the dashboard reconciles with the runs.
- [ ] Review queue override works and updates PO balances.
- [ ] `make test` green (unit, golden, Playwright).
- [ ] README, ASSUMPTIONS, EDGE_CASES, PROCESS_MAP, RULES, DEMO_SCRIPT and INTERVIEW_PREP written.
- [ ] Demo video ≤ 5:00 recorded on the prod URL (Loom), link tested in a logged-out browser.
- [ ] Email sent with both links (and the passcode) before the Day 7 deadline.

---

### Kickoff prompt for Claude Code

> Read `ROADMAP.md` completely. Then execute **Phase 0** only. Run its acceptance checks, show me the results, and
> commit. Before Phase 2, ask me to put my free `GEMINI_API_KEY` (and optionally `GROQ_API_KEY`) in `.env`
> (don't print them), and ask me for the exact current Flash model ID from AI Studio. After each later phase, stop,
> summarise what was built, list any assumptions you added to `docs/ASSUMPTIONS.md`, and wait for me to say "next".
