# Type-Safe Financial Extraction Engine

> **Prototype unstructured-to-structured AI pipeline built with Python, pydantic-ai, and Pydantic v2.**

Financial workflows rely on messy, unstructured documents—OCR scans, raw email receipts, and inconsistent invoice text—to drive downstream credit and accounting systems. Standard Large Language Model (LLM) integrations often fail in production because raw model outputs hallucinate arithmetic, drop required fields, or break JSON schemas.

I built this **Type-Safe Financial Extraction Engine** to solve that exact reliability gap: pairing the natural-language understanding of an LLM with deterministic Python schema enforcement and an automated self-correction loop.

---

## Core Engineering Highlights

- **Deterministic Guardrails Over Raw LLM Outputs:** Designed strict Pydantic v2 BaseModel contracts that intercept malformed types, currency symbols, and unformatted dates before any data touches storage.
- **Automated Arithmetic & Business-Rule Validation:** Implemented custom field and model validators that verify line-item math (quantity * unit_price == total_price) and document-level totals (subtotal + tax == total_amount_due) at runtime.
- **Self-Correcting AI Agent (pydantic-ai):** Configured a type-bound extraction agent that automatically feeds validation errors back to the LLM for retry if a schema or math check fails—rejects outputs that fail schema or arithmetic checks.
- **Resilient Data Normalization:** Cleans real-world OCR anomalies (such as erratic whitespace in " 50.00" or natural-language timestamps) into standardized floats, 3-letter ISO currency codes (USD), and ISO-8601 timestamps.
- **Clean Cloud API Integration:** Built modular, environment-driven integration with OpenAI-compatible LLM endpoints, keeping credentials isolated from source control.

---

## Tech Stack & Demonstrated Skills

| Domain | Technologies & Concepts |
| :--- | :--- |
| **Languages & Core** | Python 3.10+, Type Annotations, Environment & Dependency Management |
| **AI & Agent Frameworks** | pydantic-ai, Large Language Models (LLMs), Structured Outputs, Retry Loops |
| **Data Engineering & Validation** | Pydantic v2 (BaseModel, custom validators), Schema Validation, ETL Data Extraction |
| **API & Backend Integration** | REST / OpenAI-Compatible API Integration, JSON Serialization, Error Handling |

---

## How the Pipeline Works

~~~text
invoice_raw.txt (Unstructured)
       │
       ▼
pydantic-ai Agent (LLM Extraction) ◀──┐
       │                              │ Auto-Retry on Error
       ▼                              │
Pydantic BaseModel (Type & Math Guardrail)
       │
       ▼
output.json (Schema- and arithmetic-validated)
~~~

1. **Ingest:** Reads raw, unstructured invoice text from invoice_raw.txt.
2. **Extract:** Routes the text to a hosted LLM via an authenticated API gateway using pydantic-ai.
3. **Validate & Self-Heal:** Validates extracted fields against ValidatedInvoiceOutput. If the LLM miscalculates tax or outputs a bad format, pydantic-ai rejects the payload and prompts the model to fix the exact discrepancy.
4. **Persist:** Serializes the verified, type-safe object into output.json.

---

## Repository Structure

~~~text
type-safe-financial-extraction-engine/
├── type_safe_extractor.py   # Pydantic schemas, arithmetic validators, and pydantic-ai agent
├── invoice_raw.txt          # Sample unstructured invoice input with real-world formatting noise
├── output.json              # Verified, schema-compliant JSON output produced by the pipeline
├── requirements.txt         # Project dependencies (pydantic, pydantic-ai)
└── README.md                # Architecture and setup documentation
~~~

---

## Running Locally (Windows PowerShell)

~~~powershell
# 1. Clone the repository
git clone [https://github.com/sriyachirumamilla/type-safe-financial-extraction-engine.git](https://github.com/sriyachirumamilla/type-safe-financial-extraction-engine.git)
cd type-safe-financial-extraction-engine

# 2. Set up a virtual environment and install dependencies
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt

# 3. Configure your LLM API credentials
$env:KODEKLOUD_API_KEY="your-api-key"
$env:KODEKLOUD_BASE_URL="[https://api.ai.kodekloud.com/v1](https://api.ai.kodekloud.com/v1)"
$env:KODEKLOUD_MODEL_NAME="claude-haiku-4-5"

# 4. Run the extraction engine
python type_safe_extractor.py
~~~

---

## Verified Output (output.json)

~~~json
{
  "invoice_id": "INV-2026-89421",
  "timestamp": "2026-06-24T14:32:00Z",
  "vendor_name": "Delta Global Logistics Ltd.",
  "currency": "USD",
  "items": [
    {
      "description": "Heavy cargo container handling fees",
      "quantity": 3,
      "unit_price": 450.0,
      "total_price": 1350.0
    },
    {
      "description": "Cross-dock facility customs processing clearance surcharge",
      "quantity": 1,
      "unit_price": 125.5,
      "total_price": 125.5
    }
  ],
  "subtotal": 1475.5,
  "tax_amount": 147.55,
  "total_amount_due": 1623.05
}
~~~
