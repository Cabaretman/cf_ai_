# cf_ai_chat_canvas

A chatbot that lives entirely on Cloudflare. A Worker sends your messages to Llama 3.3 70B through Workers AI, and each chat session gets its own Durable Object to remember the conversation. You can try it at https://purple-mountain-c545.rafay11hadi.workers.dev.

To run it locally, do `npm install`, log in with `npx wrangler login`, then `npm run dev`. Even in dev the model calls go through your Cloudflare account. `npm run deploy` puts it live. Almost everything is in src/worker.js, and the system prompt lives in wrangler.toml if you want to give it a different personality.
