# Vortex Super Intelligence

A single-page AI chat app (`Vortex.html`) backed by a Cloudflare Worker (`worker.js`).
It uses free-tier model providers only and supports chat, web search, image attachments,
voice input, projects and Firebase sign-in with cloud sync.

## How it works

- **Frontend:** `Vortex.html`, hosted on GitHub Pages. It contains no private keys.
- **Backend:** a Cloudflare Worker that holds every provider key as a secret and
  forwards requests to Groq, Gemini and OpenRouter.
- **Auth and sync:** Firebase Authentication and Firestore. The Firebase web config in
  the page is public by design. Protect your data with Firestore security rules.

## Features

- Multiple Vortex models with automatic fallback if one fails or is unavailable
- Web Search through the Worker (Tavily free tier), with a Sources list on replies
- No API key needed on the official site (see Access below)
- Optional API keys for use outside the website

## Worker setup

### Bindings

| Name | Type | Purpose |
| --- | --- | --- |
| `VORTEX_KEYS` | KV namespace | Stores hashed API keys and search counters |

### Secrets (Settings, then Variables and Secrets)

| Name | Needed for |
| --- | --- |
| `GROQ_API_KEY` | Groq models |
| `GEMINI_API_KEY` | Gemini models |
| `OPENROUTER_API_KEY` | OpenRouter models |
| `TAVILY_API_KEY` | Web Search (free key from tavily.com) |
| `TURNSTILE_SECRET` | Creating API keys |
| `ADMIN_SECRET` | `/admin/keys` endpoint |

### Optional variable

| Name | Value | Effect |
| --- | --- | --- |
| `PUBLIC_ACCESS` | `off` | Requires an API key even on the official site |

Paste `worker.js` into the Worker editor and click **Deploy** after any change.
New secrets only take effect after a deploy.

## Access

Requests from `https://ramthameen67-spec.github.io` work without an API key.
Anyone else must send `Authorization: Bearer vtx_...`.
Web Search is limited to 30 searches per person per day.

Anyone can fake the site origin from a script, so open access is not strong protection.
If your free provider quotas get abused, set `PUBLIC_ACCESS` to `off`.

## API

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/` | Status and model list |
| GET | `/v1/models` | Model list |
| POST | `/v1/chat/completions` | OpenAI-compatible, streaming supported |
| POST | `/v1/search` | Body: `{ "query": "...", "max_results": 5 }` |
| POST | `/public/keys` | Create a key (Turnstile required) |
| POST | `/admin/keys` | Create a key (header `X-Admin-Secret`) |

## Deploying the site

1. Commit `Vortex.html` to your GitHub Pages repository.
2. Wait about a minute, then hard refresh or open a private tab.

## Troubleshooting

- **"Worker has no /v1/search route":** the Worker was not redeployed.
- **"Search is not configured":** `TAVILY_API_KEY` is missing or misspelled.
- **"Unknown model" or 404 from a provider:** check the model name in `MODELS` in `worker.js`.
- **Old behaviour after updating:** the page is cached, so use a private tab.

## Security

- Never put provider keys in `Vortex.html` or `worker.js`.
- If a key is ever pasted into a chat, an issue or a commit, delete it and create a new one.
- Keep Firestore rules limited so each user can only read and write their own data.
