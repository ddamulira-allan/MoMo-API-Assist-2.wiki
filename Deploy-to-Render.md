# Deploy to Render

The repository includes a Render Blueprint (`render.yaml`) that provisions the Python web service, installs `requirements.txt`, starts Gunicorn with Uvicorn workers, and uses `/health` as the health check.

## Deployment Steps

1. Push the project to a GitHub repository.
2. In Render, select **New +**, then **Blueprint**, connect the repository, and choose a branch.
3. In the service's Environment settings, add the unsynchronized secret values prompted by the Blueprint:
   - Set `GEMINI_API_KEY` to enable Gemini-powered answers. Without it, the service starts in limited local mode.
   - Add MoMo credentials (`MOMO_API_USER`, `MOMO_API_KEY`, `MOMO_COLLECTION_KEY`, `MOMO_DISBURSEMENT_KEY`) only if live lookups are required.
   - Configure Google Sheets logging variables only if logging is required.
4. If the browser client is hosted separately from the API, set `ALLOWED_ORIGINS` to trusted comma-separated origins instead of `*`.
5. Wait for the service status to become **Live**, then open the `onrender.com` URL.

The Blueprint defaults to the sandbox. Switch to production URLs, target environment, and credentials only after MTN provisions production access.

## Verify Health

```text
GET https://<your-service>.onrender.com/health
```

Expected response:

```json
{"status":"ok"}
```

## Smoke Test Without Logging

```bash
curl -X POST "https://<your-service>.onrender.com/chat" \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"What does PAYER_NOT_FOUND mean?"}],"save_to_drive":false}'
```

Keep `save_to_drive` set to `false` unless Google Sheets logging is configured.
