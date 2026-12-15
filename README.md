# cf_ai_chat_canvas

Chat app on Cloudflare. A Worker calls Llama 3.3 70B through Workers AI and keeps each session's history in a Durable Object.

Live: https://purple-mountain-c545.rafay11hadi.workers.dev

## Run

```sh
npm install
npx wrangler login
npm run dev
```

Model calls go through your Cloudflare account even in dev. `npm run deploy` to ship it.

## API

- `POST /api/session` returns `{ sessionId }`
- `POST /api/chat` with `{ message, sessionId }` returns the reply and history
- `GET /api/history?sessionId=...` returns the stored turns

## Files

- `src/worker.js`: routing, the AI call, and the `SessionDO` Durable Object
- `public/index.html`: the chat UI
- `wrangler.toml`: bindings, the system prompt (`SYSTEM_PROMPT`), and the DO migration. Bump the migration tag if you rename the class.
- `PROMPTS.md`: prompts I used while building it
