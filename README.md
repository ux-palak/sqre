# Sqre

Split group expenses with a single sentence. A calm, minimal, single-screen interaction prototype built to eliminate repetitive multi-field expense forms.

## Core Micro-Interactions
- **Live Tokenization:** Type `3000 dinner paid by me` or `1200+400 drinks paid by Priya` and watch plain text morph into editable, color-bordered pills.
- **Missing-Variable Prompt:** When split details are omitted, a compact inline strip slides up to ask who's in—no chatbot bubbles, no screen jumps.
- **Smart Exclusions & Inline Math:** Parses `2400 cab except Aarav` and inline arithmetic (`+`, `-`, `*`, `/`) directly in the entry bar.
- **5-Second Undo Safety Net:** Deleting an expense or settling a balance triggers a draining Undo bar instead of a blocking confirmation modal.
- **Zero-Friction Manual Fallback:** One tap opens a classic manual entry sheet wired to the exact same live state.

## Project Structure
```text
sqre/
├── index.html          # Semantic layout & mobile viewport wrapper
├── css/
│   ├── tokens.css      # Color, typography, shadow & motion tokens
│   └── styles.css      # Calm editorial minimal UI & micro-animations
├── js/
│   ├── data.js         # Seed ledgers, share math & greedy debt simplification
│   ├── parser.js       # Natural-language, inline math & exclusion parser
│   └── app.js          # State, rolling numbers, rendering & interactions
├── assets/
│   └── favicon.svg     # Minimal vector app icon
├── .gitignore
├── LICENSE
└── README.md
```

## Run Locally
Zero dependencies or build steps. Open `index.html` directly in any modern browser.

## Deploy on GitHub Pages
1. Push this repository to GitHub.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch** → `main` → `/ (root)` and click **Save**.
