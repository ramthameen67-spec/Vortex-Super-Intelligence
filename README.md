# Vortex Super Intelligence

A multi-model AI web app in a single HTML file.

## Features

- **Chat** with Gemini, Groq and OpenRouter models, with web search and image generation
- **Vortex Code** coding assistant
- **Agents** with their own model, instructions, chat history and memory
- **AI Tools:** Model Arena, AI Council, Deep Research, Smart Router, Prompt Enhancer, Self-Check, Translator, Voice, Browser, Workflows, Workspaces, Search, Analytics and Preferences
- **API Keys** for connecting your own apps
- Sign in with username, email, Google, GitHub or as a guest

## Setup

1. Upload `Vortex.html` to your repository (rename it to `index.html` if it is your home page).
2. Turn on GitHub Pages under **Settings → Pages**.
3. Open your `github.io` address.

## Backend

| Service | Used for |
| --- | --- |
| `vortex-api` (Cloudflare Worker) | AI models and API keys |
| `vortex-image` (Cloudflare Worker) | Image generation (FLUX.1 schnell) |
| `vortex-browser` (Cloudflare Worker) | Reading web pages |
| Firebase | Sign-in and accounts |

The image and browser Workers only accept requests from `github.io` pages. If you use another domain, update their allowed origin.

Keep provider keys in Cloudflare **Secrets**. Never put them in the HTML file or this repository.

## API example

```bash
curl https://vortex-api.ramthameen67.workers.dev/v1/chat/completions \
  -H "Authorization: Bearer YOUR_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"Vortex/Core:free","messages":[{"role":"user","content":"Hello"}]}'
```

## Notes

- Agents, workspaces, workflows and analytics are saved on the device, so they do not sync between devices.
- Voice needs a browser with speech recognition, such as Chrome.
- AI can make mistakes. Check important information.
