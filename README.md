# Vortex Super Intelligence

Vortex Super Intelligence is a web-based AI chat interface that connects to multiple AI model providers through a Cloudflare Worker.

## Live website

[Open Vortex Super Intelligence](https://ramthameen67-spec.github.io/Vortex-Super-Intelligence/)

## Features

- AI chat interface with model selection
- Access to models from Groq, Google Gemini and OpenRouter
- Vortex API key creation and authentication
- Cloudflare Turnstile verification
- Server-side provider API keys

## Architecture

- **Frontend:** HTML, CSS and JavaScript hosted on GitHub Pages
- **Backend:** Cloudflare Workers
- **Storage:** Cloudflare KV for Vortex API keys
- **Verification:** Cloudflare Turnstile

The browser sends requests to the Worker, which authenticates the request and routes it to the appropriate AI provider.

## Getting started

1. Open the live website.
2. Create a Vortex API key and complete the verification.
3. Select an available model and send a message.

Model availability and usage limits depend on the configured providers.

## Deployment

### Frontend

1. Upload `index.html` to the repository.
2. Enable GitHub Pages in the repository settings.
3. Configure the frontend to use your deployed Worker URL.

### Backend

Deploy the Worker on Cloudflare and configure the following secrets:

- `GROQ_API_KEY`
- `GEMINI_API_KEY`
- `OPENROUTER_API_KEY`
- `TURNSTILE_SECRET_KEY`
- `ADMIN_SECRET`

Bind a Cloudflare KV namespace as `VORTEX_KEYS`. Configure your Turnstile widget and use its public site key in the frontend.

**Security:** Never commit provider API keys, Turnstile secret keys or admin secrets to GitHub. Store them as Cloudflare Worker secrets instead.

## API endpoints

| Endpoint | Purpose |
| --- | --- |
| `/v1/models` | List available models |
| `/v1/chat/completions` | Send a chat request |
| `/public/keys` | Create a Vortex API key |
| `/admin/keys` | Manage keys through the admin interface |

## Project status

The Worker is online. End-to-end chat and key creation should be tested after deployment. Image generation and web search are not currently supported by the Worker.

## License

No license has been specified yet.
