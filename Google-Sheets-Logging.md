# Optional Google Sheets Q&A Logging

When enabled, the browser chat logs each latest question, its reply, and a UTC timestamp. External API clients opt in by passing `"save_to_drive": true` to `/chat`.

## Privacy and Redaction

Phone numbers and UUID-formatted references are redacted before saving. Chats are logged, so users should avoid entering other personal or sensitive information.

## Setup Steps

1. In Google Cloud, enable the Google Sheets API and Google Drive API, then create a service account.
2. Share the Drive folder with the service account's `client_email`:
   - My Drive folder: Grant Editor access.
   - Shared Drive: Add the account as Contributor or Content manager.
3. Configure environment variables:
   - `GOOGLE_DRIVE_FOLDER_ID`: Folder ID from the Drive URL.
   - `GOOGLE_SERVICE_ACCOUNT_JSON`: Service account JSON stored as a secret in Render or `.env` locally. Never commit or share it.
   - `GOOGLE_SHEETS_RANGE` (optional): Defaults to `Sheet1!A:C`.
   - `GOOGLE_SHEETS_SPREADSHEET_ID` (optional): Use an existing Sheet you created.

If `GOOGLE_SHEETS_SPREADSHEET_ID` is omitted or missing, the app finds or creates **MoMo API Q&A Log** inside the configured Drive folder with headers `Timestamp`, `Question`, and `Answer`.

## Use Saved Logs

Saved entries act as a human review queue, not automatic model training. Review useful answers, verify accuracy, and add generalized, trusted guidance to `knowledge.md`.
