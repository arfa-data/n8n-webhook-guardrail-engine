# n8n Webhook Guardrail & Routing Engine

A platform-agnostic, defensive automation workflow built in **n8n** that prevents dirty webhook payloads and silent API failures from corrupting downstream CRMs or dropping leads.

> **The Plain-English Analogy:**  
> Think of this workflow as a **smart front-desk receptionist** for incoming leads. Instead of throwing messy form submissions straight into a database and hoping for the best, it cleans the data, stamps a receipt to prevent duplicates, blocks incomplete records, retries politely if the destination API glitches, and logs an alert if delivery fails.

---

## Architecture

![Workflow Architecture](architecture.png)

1. **`Webhook` (Trigger)**  
   Receives raw, unvalidated `POST` payloads containing lead details (e.g., messy casing, unformatted phone numbers, missing fields).

2. **`Normalize & Idempotency` (JavaScript Code Node)**  
   * Sanitizes whitespace, casing, and extensions.
   * Formats phone numbers to **E.164** standard.
   * Generates a deterministic `idempotency_key` (combining normalized email + property/context) so duplicate submissions or retries do not create duplicate records.

3. **`Gate: Ready for Sync?` (If Node)**  
   Validates `ready_for_crm_sync === true` before spending downstream API calls:
   * **`true` ➔ `Dispatch to CRM / Dialer (Mock)`:** Dispatches a clean JSON `POST` payload (tested against `https://httpbin.org/post`) with **Retry On Fail** enabled (`3` tries, `1000ms` wait) and **On Error** set to `Continue (using error output)`.
   * **`false` ➔ `Quarantine Payload`:** Routes malformed or incomplete leads into a quarantine structure stamped with `quarantine_status: "NEEDS_REVIEW"`, specific `failure_reasons`, and an ISO timestamp.

4. **`Fallback Alert Log` (Error Output Branch)**  
   Captures requests where all retries are exhausted and logs structured failure metadata (`alert_type: "DISPATCH_RETRY_EXHAUSTED"`, `idempotency_key`, `email`, `error_message`, `logged_at`) so no lead is silently dropped.

---

## Engineering Patterns Used
* **Data Normalization:** E.164 phone parsing & strict payload sanitization
* **Idempotency:** Deterministic keys to eliminate duplicate writes on retries
* **Conditional Gating:** Fail-fast validation before external HTTP requests
* **Resilience & Fault Tolerance:** Configurable retry backoff + explicit error-output routing
* **Dead-Letter / Quarantine Handling:** Structured logs for both bad inputs and failed dispatches

---

## How to Import & Test
1. Download `webhook-guardrail-engine.json` from this repository.
2. In **n8n**, click **Create Workflow** ➔ **`...` menu** ➔ **Import from File**.
3. Send a test `POST` payload to the Webhook test URL (or pin sample data on the Webhook node).
4. **Happy Path:** Valid email & phone route out of `Dispatch to CRM / Dialer (Mock)` (`Success`).
5. **Quarantine Path:** Send a payload missing an email or valid phone to verify routing into `Quarantine Payload`.
6. **Fallback Path:** Temporarily set the HTTP Request URL to `https://httpbin.org/status/500` to trigger 3 retries and route into `Fallback Alert Log`.
