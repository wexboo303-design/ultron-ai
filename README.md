# ULTRON

Personal AI assistant: chat, code, voice. Zero dependencies (Node 18+).

## Run locally
`cp .env.example .env`, add at least one API key, then `node server.js` and open http://localhost:3000

## Deploy (GitHub + Render)
1. Push this folder to a GitHub repo.
2. Render > New > Web Service > pick the repo (render.yaml is included). Build: `npm install`, Start: `node server.js`.
3. Render > Environment: add your keys (GEMINI_API_KEY, GROQ_API_KEY, ...). Set ACCESS_CODE so only people you trust can use your keys.
4. Open the Render URL. Pick provider and model in Settings.

## Your own model (CNX)
Host it behind an OpenAI-compatible API, then set CUSTOM_BASE_URL (e.g. https://your-host/v1), CUSTOM_API_KEY and CUSTOM_MODEL. It appears in Settings as "CNX".
