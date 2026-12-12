# Vortex

Vortex is a single-file AI chat app. Everything lives in `Vortex.html`, so there is nothing to build or install.

## Features

- Chat with streaming replies, a thinking indicator, and web search
- Image creation and image follow-up edits
- Attach files and images to messages
- Vortex Code, a built-in coding workspace powered by Vortex Syntax, with an Effort button (Low, Medium, High) and a live line count for the code it writes
- Accounts with email or username, Google, GitHub, or guest sign-in
- Saved accounts on the device, with a show/hide eye on the password box
- Pinned chats, chat search, and per-chat options
- Themes, personalities, and custom instructions
- Admin panel for managing accounts

## Sidebar

| Button | What it does |
| --- | --- |
| New chat | Starts a fresh chat |
| Vortex Code | Opens the coding workspace |
| Search chats | Filters your chat list |
| Images | Gallery of every image you have generated, plus a Create button |
| Library | Files and images you have attached in chats |
| Customize | Personality, color theme, text size, and custom instructions |
| Settings | Full settings window |
| Projects | Group related chats and start new chats inside a project |
| Scheduled | Prompts that run automatically at a set time |

### Projects

Create a project from the Projects panel, open it to see its chats, and tap New chat to start one inside it. You can also add an existing chat from its menu with Add to project. Deleting a project keeps its chats.

### Scheduled prompts

Give a prompt a name, a time, and a repeat (once, daily, or weekly). When the time arrives, Vortex opens a new chat and sends the prompt.

Scheduled prompts only run while Vortex is open. If the app is closed at the scheduled time, the prompt runs the next time you open it.

## Running it

1. Put `Vortex.html` on any static host, or serve it locally:

   ```bash
   python3 -m http.server 8000
   ```

2. Open `http://localhost:8000/Vortex.html` in your browser.

Sign-in needs the Firebase project configured inside the file. For Google or GitHub sign-in, add your site's domain under Authorized domains in Firebase Authentication.

## Data

Chats, settings, projects, and scheduled prompts are stored in your browser's local storage, per account. Generated images are stored in the browser's IndexedDB. Clearing site data removes them.

## Keyboard shortcuts

| Keys | Action |
| --- | --- |
| Enter | Send message |
| Shift+Enter | New line |
| Arrow Up / Down | Recall earlier messages |
| Ctrl+K | New chat |
| Ctrl+B | Toggle sidebar |
| Ctrl+. | Focus mode |
| Ctrl+/ | Show shortcuts |
| Esc | Stop a reply or close panels |
