# Vortex Super Intelligence

A multi-model AI web app in a single HTML file.

## Features

- **Chat** with Gemini, Groq and OpenRouter models, with web search and image generation
- **Vortex Code** coding assistant
- **Agents** with their own model, instructions, chat history and memory
- **AI Tools:** Model Arena, AI Council, Deep Research, Smart Router, Prompt Enhancer, Self-Check, Translator, Voice, Browser, Workflows, Workspaces, Search, Analytics and Preferences
- **API Keys** for connecting your own apps
- Sign in with username, email, Google, GitHub or as a guest
 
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
- Your API Key will always start with vtx
  
