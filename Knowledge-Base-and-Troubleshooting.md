# Knowledge Base and Troubleshooting

## Updating the Knowledge Base

Editable instructions and MTN MoMo API guidance live in the repository-root `knowledge.md` file.

The server reads `knowledge.md` on every Gemini-powered `/chat` request, so updates apply on the next request without a restart.

## Common Issues

### Saving reports as failed but the reply appears

The API does not discard the AI reply when Google Sheets logging fails. Check:

- `GOOGLE_DRIVE_FOLDER_ID`
- `GOOGLE_SERVICE_ACCOUNT_JSON`
- Whether the browser widget is running without logging configured

### Google API 403 error

Confirm that the Google Drive API is enabled, the folder ID is correct, and the service account has permission to create files in the folder. Inspect server logs for Google's exact status and message.

### Network or service error in chat

Check `/health`, rate limits (30 requests per minute per IP), and `ALLOWED_ORIGINS` if the frontend is hosted on a separate domain.

### Missing live lookup results

Confirm `GEMINI_API_KEY` and all four MoMo credentials are set:

- `MOMO_API_USER`
- `MOMO_API_KEY`
- `MOMO_COLLECTION_KEY`
- `MOMO_DISBURSEMENT_KEY`

Also verify that the credentials match the configured target environment.
