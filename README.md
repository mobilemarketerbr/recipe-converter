# Recipe Converter

A recipe conversion tool: recognizes recipes from text, screenshots, or pasted images, then scales them for pan size, layer count, and unit conversion, with translation support.

## Features

- Recipe recognition from pasted text, uploaded screenshot, or clipboard paste (Ctrl+V)
- Pan size & shape conversion (round/rectangular), scaled by area ratio
- Cake layer count scaling, combined with pan size
- Component-aware scaling for cakes: sponge/filling/syrup scale linearly; cream/buttercream scales by a configurable between-layers/top/sides split; ganache scales separately (top-only logic)
- Cup/tbsp/tsp/oz/ml → grams conversion using a built-in density table, with AI fallback for uncommon ingredients
- Translation between English, Russian, and Portuguese (BR), preserving units in the target language's convention
- Catalog tab to save and revisit converted recipes (stored in browser localStorage)

## API Key Setup

The app talks to Claude (Anthropic API) for recipe recognition, density estimation, and translation. There are two ways to provide a key, and the app switches between them automatically — no manual toggle needed:

**Option A — server-side key (personal/local use).** Add `ANTHROPIC_API_KEY` to a `.env` file in the project root:

```
ANTHROPIC_API_KEY=sk-ant-...
```

The app uses it automatically through the built-in backend proxy (`/api/claude`) — the key stays server-side and never reaches the browser.

**Option B — bring your own key.** If no server-side key is configured (e.g. you cloned the repo from GitHub without a `.env`), the app automatically falls back to prompting for your own Anthropic API key in the UI (via the "⚙ API key" button in the header). It's stored only in your browser's `localStorage` and sent directly to Anthropic's API — never to any server of ours.

Get a key at [console.anthropic.com](https://console.anthropic.com).

## Running Locally

```bash
git clone <repo-url>
cd recipe-converter
npm install -g vercel   # if not already installed
```

Add your API key (see [API Key Setup](#api-key-setup) above), then:

```bash
vercel dev
```

Open [http://localhost:3000](http://localhost:3000).

## Note

This is a personal prototype / portfolio project, not a production service, built iteratively with Claude Code. Density values, cream-split defaults, and similar heuristics are approximate — good enough for home baking, not lab-grade precision.
