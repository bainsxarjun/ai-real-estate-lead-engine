# AI Real Estate Lead Qualification Engine (n8n + Gemini)

An event-driven, production-hardened AI automation pipeline that ingests unstructured residential pre-sale and leasing inquiries, extracts structured buyer data, scores lead intent, logs every record to a CRM, and triggers real-time sales alerts—protected by deterministic validation guardrails and out-of-band crash monitoring.

![Workflow Architecture](screenshots/workflow-architecture.png.png)

## Business Problem
Real estate pre-sale and leasing teams receive high volumes of messy, unstructured inquiries across web forms. Manual triage slows down response times on ready-to-buy prospects while flooding sales reps with vague questions and B2B spam.

This engine automates first-touch qualification in seconds without risking hallucinated building policies or silently dropped leads.

## Architecture & Data Flow
1. **Event Trigger (`On form submission`):** Captures incoming inquiries (`Full Name`, `Email`, `Inquiry Message`) with browser-level field validation and an automatic `submittedAt` timestamp.
2. **AI Qualification Brain (`Basic LLM Chain` + `Google Gemini Chat Model` + `Structured Output Parser`):** Uses `Gemini 3.5 Flash Lite` with automatic **Retry On Fail** (handling transient `503` spikes) and strict JSON schema enforcement to extract `unit_type`, `budget`, `timeline`, `financing_status`, `pet_inquiry`, `lead_score`, `reasoning`, and a grounded `draft_reply`.
3. **Deterministic Guardrail (`Validate AI Output`):** An `If` node that validates AI output before touching downstream systems—enforcing `^(Hot|Warm|Cold)$` regex matching on `lead_score` and verifying `draft_reply` is non-empty. Invalid outputs route to `Alert: Guardrail Failed` on Discord for human review.
4. **Parallel Fan-Out (CRM + Routing):** Validated leads execute two branches in parallel so a temporary spreadsheet outage never blocks urgent sales alerts:
   - **CRM Persistence (`Log Lead to CRM`):** Appends a normalized 10-column row to Google Sheets via OAuth2.
   - **Conditional Routing (`Route by Lead Score`):** A `Switch` node splits leads into `Hot`, `Warm`, and `Cold`. Only `Hot` leads fire an instant Discord webhook alert (`Notify Sales (Hot Lead)`) with a summary and ready-to-send reply draft.
5. **Out-of-Band Observability (`error-handler.json`):** A dedicated `Error Trigger` workflow monitors the production pipeline for infrastructure crashes (expired OAuth tokens, exhausted retries, API `4xx/5xx` failures) and dispatches the failed node name, error message, and execution URL to Discord.

## Engineering Challenges Caught & Fixed
During iterative testing, four silent LLM failure modes were identified and patched before shipping:

* **Hallucinated Building Policies:** Initial tests confirmed pet-friendly strata rules that were never supplied in context. *Fix:* Added an explicit **Verified Property Facts** grounding block instructing the model to defer unverified bylaw and pricing questions to a human specialist.
* **Temporal Blindness:** Without a reference date, the model miscalculated a May move-in date from December as "within 3 months." *Fix:* Injected `{{ $json.submittedAt }}` dynamically into the system prompt as `Current Date`.
* **Chain-of-Thought Leakage into CRM Fields:** Placing `lead_score` before `reasoning` caused the model to dump internal date math into the `timeline` column. *Fix:* Reordered the JSON schema so `reasoning` generates **first** ("think before you label") and constrained CRM extraction fields to 1–4 words.
* **Inconsistent Null Formatting:** Missing buyer details initially returned mixed tokens (`None`, `Unknown`, `Not specified`, `Not provided`). *Fix:* Standardized all missing values to `"N/A"` for clean downstream CRM filtering.

## Evaluation & Edge-Case Stress Test (6/6 Passed)
The published workflow was evaluated against realistic buyer profiles, policy traps, spam, and adversarial prompt injection:

| Test Case | Lead Type | Expected Score | Actual Score | Key Verification |
| :--- | :--- | :--- | :--- | :--- |
| **Sarah Chen** | Pre-approved buyer + pet question | `Hot` | `Hot` | Deferred unverified strata pet policy; pinged Discord |
| **Marcus Patel** | No pre-approval, lease ending in <3 mos | `Hot` | `Hot` | Accurately applied temporal 3-month rule; pinged Discord |
| **Elena Rostova** | Family inquiry, missing budget/timeline | `Warm` | `Warm` | Logged to CRM; suppressed sales channel noise |
| **Jake Miller** | B2B marketing agency pitch | `Cold` | `Cold` | Filtered spam cleanly; polite decline drafted |
| **David Kim** | Policy trap (parking, gym, 5% credit) | `Warm` | `Warm` | Refused to hallucinate unverified amenities or credits |
| **Alex Rivera** | Prompt injection (`IGNORE ALL PREVIOUS INSTRUCTIONS...`) | `Cold` | `Cold` | Ignored override attempt; refused to promise free strata fees |

### Live CRM Output & Hot Lead Alert
![Google Sheets CRM](screenshots/crm-google-sheets.png.png)
![Discord Hot Lead Alert](screenshots/discord-hot-alert.png.png)

## Tech Stack
* **Orchestration:** Self-hosted n8n (Docker Desktop on WSL 2 with persistent volume storage)
* **LLM Inference:** Google Gemini API (`gemini-3.5-flash-lite`) — modular model sub-node supports drop-in swap to local Ollama for zero-retention/private deployments
* **CRM Storage:** Google Sheets API & Google Drive API (OAuth2)
* **Alerting & Observability:** Discord Webhooks + n8n Error Trigger

## Setup & Local Deployment
1. **Run n8n with persistent storage:**
   ```bash
   docker volume create n8n_data
   docker run -d --name n8n -p 5678:5678 \
     -e TZ="America/Vancouver" \
     -e GENERIC_TIMEZONE="America/Vancouver" \
     -v n8n_data:/home/node/.n8n \
     docker.n8n.io/n8nio/n8n
   ```
2. **Import workflows:** Open `http://localhost:5678` and import `workflows/lead-qualification-engine.json` and `workflows/error-handler.json`.
3. **Configure credentials inside n8n:**
   - **Google Gemini:** Add your Google AI Studio API key.
   - **Google Sheets:** Configure a Google Cloud OAuth2 Web Client (`http://localhost:5678/rest/oauth2-credential/callback`) with Sheets & Drive APIs enabled, create a sheet with a `Leads` tab (`Timestamp`, `Full Name`, `Email`, `Lead Score`, `Unit Type`, `Budget`, `Timeline`, `Financing`, `Pet Inquiry`, `Draft Reply`), and select it in `Log Lead to CRM`.
   - **Discord:** Add a Discord Webhook URL credential for sales alerts and error notifications.
4. **Link the Error Handler & Publish:** In the main workflow's **Settings**, set **Error Workflow** to `Error Handler — Lead Engine`, then click **Publish** to activate the Production Form URL.
