Welcome to the MoMo-API-Assist-2 wiki!
# MoMo-API-Assist Wiki

MoMo API AI Assist is a browser-based AI support agent for MTN MoMo Open APIs. It helps developers and merchants ask questions, troubleshoot errors, and check live transactions (when configured) across:

- Collections and Disbursements
- Refunds and Account Validation
- Error Codes and Sandbox Testing
- Go-Live Requirements

## Key Capabilities

- **Web Chat Widget:** Preserves up to the last 20 messages per request, supports Enter to send and Shift+Enter for newlines, and includes an in-memory support ticket flow for unresolved issues.
- **Hot-Reloadable Knowledge Base:** Reads `knowledge.md` from the repository root on every Gemini-powered `/chat` request. Edits take effect immediately without restarting the server.
- **Graceful Operating Modes:** Runs without API keys in limited local mode, enables full AI guidance with `GEMINI_API_KEY`, and supports live account and transaction lookups when MoMo credentials are configured.
- **Optional Google Sheets Q&A Logging:** Saves questions, replies, and UTC timestamps to a Drive-hosted spreadsheet with automatic redaction of phone numbers and UUIDs.

## Wiki Pages

- [Local Setup and Operating Modes](Local-Setup)
- [Deployment to Render](Deploy-to-Render)
- [Google Sheets Q&A Logging](Google-Sheets-Logging)
- [API Reference and Rate Limits](API-Reference)
- [Knowledge Base and Troubleshooting](Knowledge-Base-and-Troubleshooting)
