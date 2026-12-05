# columba-n8n-infra

A Render Blueprint for deploying the n8n stack I use for business automation workflows. It provisions n8n and a managed Postgres database, then connects them automatically.

## Deploy

In the Render Dashboard, choose **New → Blueprint** and point it at the repository or folder containing `render.yaml`. Render creates both services and wires the database connection; you do not need to enter a database connection string.

## Free tier

The Blueprint uses Render’s free plan for both services. n8n stores workflow and credential data in Postgres, so it does not need a persistent disk. The web service may spin down after about 15 minutes of inactivity, which can delay the next webhook call while it starts. Render’s Starter plan for n8n is listed as $7/month if you need to avoid that cold start.

## Set these yourself

When prompted, provide values for `N8N_BASIC_AUTH_USER`, `N8N_BASIC_AUTH_PASSWORD`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `ANTHROPIC_API_KEY`, `TELEGRAM_NOTIFY_CHAT_ID`, and `N8N_WEBHOOK_SECRET`. The Blueprint generates `N8N_ENCRYPTION_KEY` and sets the provider, model defaults, and timezone.
