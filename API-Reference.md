# API Reference and Chat Widget Behavior

## Endpoints

| Endpoint | Method | Purpose |
|---|---|---|
| `/health` | GET | Health check returning `{"status":"ok"}`. |
| `/chat` | POST | Sends conversation history and returns the generated reply. |

## Chat Request Payload

```json
{
  "messages": [
    { "role": "user", "content": "What does PAYER_NOT_FOUND mean?" }
  ],
  "save_to_drive": false
}
```

## Limits and Behavior

- **Conversation Window:** The widget sends the most recent 20 messages to `/chat`.
- **Rate Limiting:** 30 requests per minute per client IP.
- **Support Tickets:** Stored in memory for the lifetime of the running process and are not forwarded to an external ticketing system.

## Example Prompts

- How do I create a Request to Pay in the sandbox?
- What does error code PAYER_NOT_FOUND mean?
- Check the status of my transaction with reference ID `123e4567-e89b-12d3-a456-426614174000`.
