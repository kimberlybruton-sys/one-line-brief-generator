# One-Line Brief Generator

- **Project ID: p-145**
- **Live Demo:** https://kimberlybruton-sys.github.io/one-line-brief-generator/
- **Visibility:** Public static web app (Bring Your Own Key — hosted on GitHub Pages)
- **Stack:** Single-file HTML, CSS, and JavaScript + direct browser REST calls to your chosen AI provider

## Purpose — Curing Writer's Block for Technical Briefs
Built specifically to **cure writer's block** when staring at the top of a blank technical brief. Answer a short structured interview and generate 10 distinct, punchy **one-line descriptors** using any supported AI provider API key—then generate fresh rounds, refine angles, riff on favorites, and save your top picks locally in your browser.

### Scope & Boundaries
- **What it creates:** Single-sentence, one-line descriptors sized for the **header, subtitle, or title field** of a technical brief.
- **What it intentionally does not create:** Longer executive summaries, fuller project descriptions, or technical specifications. Its job is strictly to get you unstuck on that opening line.

## Supported AI Providers (BYOK)
Click the **API Key** button in the top-right header (or enter a key when prompted on Generate) and choose any supported provider:

- **Google Gemini** (default model: `gemini-3.5-flash-lite`)
- **OpenAI** (default model: `gpt-4o-mini`)
- **Anthropic Claude** (default model: `claude-sonnet-4-6`)
- **OpenRouter** (default model: `openrouter/auto`)
- **Custom (OpenAI-compatible)** — any HTTPS `/v1/chat/completions` endpoint that allows browser CORS (such as Groq, Mistral, xAI, Together, or local Ollama on `http://localhost`)

Common key prefixes (`AIza…`, `sk-ant-…`, `sk-or-…`, `gsk_…`, `xai-…`, `sk-…`) are auto-detected. Click **Load models** in the modal to fetch the live list of models enabled for your API key, or type any model ID directly.

## Privacy & Storage
- **API key (tab memory only):** Kept strictly inside an isolated JavaScript closure for the active browser tab so you can generate, regenerate, and refine multiple rounds without re-pasting. It is **never** hardcoded, **never** saved to `localStorage`, `sessionStorage`, cookies, or HTTP cache (`cache: "no-store"`, `credentials: "omit"`), **never** auto-filled or offered to browser password managers, and **automatically wiped** when you refresh, navigate away, or close the tab (or click **Clear key**). Requests go directly from your browser to your chosen provider.
- **Favorites & drafts (browser `localStorage`):** Saved favorites (`olbg-favs-v1`) and interview drafts (`olbg-draft-v1`) are stored privately in each visitor's own browser.

## How to Run Locally
Because this is a self-contained single-file app, you can run it either way:

1. **Direct open:** Double-click `index.html` (or open it in your browser).
2. **Local static server (recommended for consistent `localStorage` across sessions):**
   ```powershell
   cd C:\Users\KimberlyBruton\Projects\one-line-brief-generator
   python -m http.server 8080
   ```
   Then open `http://localhost:8080` in your browser.

It can also be published directly as a static site via **GitHub Pages** with no build step or backend required.
