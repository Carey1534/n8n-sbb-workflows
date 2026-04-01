# n8n-sbb-workflows

End-to-end client automation pipeline for SBB. Handles lead intake from multiple sources, normalizes contact data, generates AI-drafted responses, and tracks analytics — all wired together as a modular workflow system.

## Stack
- **Triggers**: Webhooks, Gmail, Schedule, Tally forms
- **Integrations**: Google Sheets, Slack, Gmail
- **AI**: OpenAI (via n8n LangChain nodes)

## Architecture

```
Intake (Gmail / Tally)
        ↓
Normalizer (dedup, format, route)
        ↓
Responder (AI draft + send)
        ↓
Analytics (reporting + Slack alerts)
```

## Workflows

| Workflow | Description |
|----------|-------------|
| `SBB-Intake_Gmail` | Polls Gmail on a schedule for new leads and forwards to the normalizer |
| `SBB-Intake_Tally_1` | Webhook receiver for Tally form submissions, passes data to the normalizer |
| `SBB-Normalizer-1` | First normalization pass — deduplicates, formats, and routes new contacts to Google Sheets |
| `SBB-Normalizer_2` | Second normalization pass — handles edge cases and merges duplicate records |
| `SBB-Responder_3` | AI agent drafts and sends personalized responses based on normalized lead data |
| `SBB-Analytics` | Runs on a schedule, calculates pipeline metrics from Google Sheets, posts summary to Slack |
| `SBB-Global_Error` | Global error handler sub-workflow (placeholder for error routing) |

## Setup
1. Import all workflows into n8n via **Settings > Import** — import in the order listed above
2. Configure credentials: Gmail, Google Sheets, Slack, OpenAI
3. Replace `YOUR_EMAIL@gmail.com` / `YOUR_EMAIL@proton.me` placeholders with your actual addresses
4. Set the Tally webhook URL in your Tally form to point to `SBB-Intake_Tally_1`
5. Activate workflows in order: Intake → Normalizers → Responder → Analytics
