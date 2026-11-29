# Demo 2 — Adversarial Proposal & Scope Guardrail (n8n Bundle)

This bundle contains the sanitized n8n workflows and Lagos/Naira seed data for the **Adversarial Proposal & Scope Guardrail** demo.

## 6-Step Setup

1. **Create n8n Credentials:**
   - **OpenAI-Compatible (NVIDIA Nemotron):** Base URL `https://integrate.api.nvidia.com/v1`, API Key `YOUR_NVIDIA_API_KEY`.
   - **Gmail OAuth2:** Connect your agency Gmail account (`YOUR_GMAIL_CREDENTIAL_ID`).
   - **Telegram Bot API:** Create a bot via `@BotFather` (`YOUR_TELEGRAM_CREDENTIAL_ID`) and note your `YOUR_TELEGRAM_CHAT_ID`.

2. **Import the 3 Workflows:**
   Import all JSON files from `workflows/` into n8n:
   - `workflows/Proposal_Scope_Guardrail_Error_Handler.json`
   - `workflows/Proposal_Scope_Guardrail_Approval_Responder.json`
   - `workflows/Proposal_Scope_Guardrail_Main.json`

3. **Create Data Table & Re-bind Credentials / Placeholders:**
   - In n8n **Data Tables**, create a table named `Demo2_Pending_Proposals` (columns: `proposal_id`, `status`, `client_name`, `submitter_email`, `total_ngn`, `sow_html`, `flags_summary`) and copy its Table ID.
   - Open each imported workflow and replace:
     - `YOUR_NVIDIA_CREDENTIAL_ID` → your NVIDIA OpenAI-compatible credential
     - `YOUR_GMAIL_CREDENTIAL_ID` → your Gmail OAuth2 credential
     - `YOUR_TELEGRAM_CREDENTIAL_ID` → your Telegram credential
     - `YOUR_TELEGRAM_CHAT_ID` → your Telegram chat ID
     - `YOUR_PENDING_PROPOSALS_TABLE_ID` → your `Demo2_Pending_Proposals` Data Table ID (once in `Proposal_Scope_Guardrail_Main.json`, twice in `Proposal_Scope_Guardrail_Approval_Responder.json`)

4. **Bind Error Workflow:**
   In `Proposal_Scope_Guardrail_Main` → **Settings** → **Error Workflow**, select `Proposal_Scope_Guardrail_Error_Handler`.

5. **Publish & Activate:**
   Publish and activate all three workflows. Verify the Form Trigger loads at `http://YOUR_N8N_HOST:5678/form/demo2-proposal-guardrail`.

6. **Test with Seed Data:**
   Use the sample transcripts in `seed-data/` (`transcript-01-clean-scope.txt`, `transcript-02-hidden-reqs.txt`, `transcript-03-underpriced.txt`) to test clean vs. flagged proposals.

## Safe Testing with `dry_run`

When testing via the webhook (`POST /webhook/demo2-proposal-test`), pass `"dry_run": true` in the JSON payload. The `Dry Run?` gate in `Proposal_Scope_Guardrail_Main` suppresses **all** outbound Telegram and Gmail sends and returns the formatted JSON (including `sow_markdown`, `itemized_quote`, `vat_ngn`, `total_ngn`, and `flags`) directly in the HTTP response.

For extra safety during tests, always use a `.invalid` submitter address (e.g., `dryrun-test@example.invalid`).
