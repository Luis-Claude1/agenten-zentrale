# Agenten-Zentrale

A visual app for building and managing teams of AI agents, made for beginners and for phones.

**Status: work in progress.** Expect bugs and changes. The interface is in German.

## What it does

- Build a team: add ready-made agents like building blocks or write your own
- Connect agents as boxes and decide who reports to whom
- Give one agent a task: it splits the work among its team and combines the results
- Watch who is working, see the sources and look up past results
- Install it on the home screen as a web app

## Supported AI providers

| Provider | Web version (this repo) |
| --- | --- |
| Claude, with your own API key | Yes |
| ChatGPT, Gemini, LM Studio, Claude Code | Not yet. They need a separate Mac version that is not in this repo |

## Run it

There is no build step and there are no dependencies. Serve the folder with any static web server:

```
python3 -m http.server 8000
```

Then open http://localhost:8000 and add your Claude API key under Einstellungen > Verbindung.

## Your data and your API key

- Projects, agents, results and the API key are stored in your browser on your device.
- The API key is **not encrypted** there. Only use the app on your own device and set a spending limit for the key.
- Tasks are sent directly from your browser to the Claude API. Usage is billed to your account.
- Never put an API key in the code, an issue or a pull request.

## Files

- `index.html`: interface and team logic
- `claude.js`: connection to the AI providers and local storage
- `sw.js`, `manifest.webmanifest`: offline support and installation
- `_headers`: security headers for Cloudflare

## License

MIT, see `LICENSE`.

This is an independent project. It is not affiliated with Anthropic, OpenAI, Google or LM Studio.
