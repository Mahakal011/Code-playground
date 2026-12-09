# React CodePen Clone

A CodePen-style online code playground built with React. Write HTML, CSS, and JavaScript side by side and see the live output instantly in a preview pane — just like [CodePen](https://codepen.io).

## Features

- **Three-pane editor** — HTML, CSS, and JS editors powered by CodeMirror with syntax highlighting and line numbers
- **Live preview** — output updates automatically in an iframe with a 250ms debounce
- **Collapse/expand editors** — shrink any editor pane to focus on one language at a time
- **Persistent storage** — your code is saved to `localStorage` and restored when you revisit
- **Sandboxed iframe** — preview runs in a sandboxed iframe (`allow-scripts`) for safety

## Tech Stack

| Layer    | Technology                              |
| -------- | --------------------------------------- |
| UI       | React 16                                |
| Editor   | CodeMirror 5 + react-codemirror2        |
| Icons    | Font Awesome (React wrapper)            |
| Tooling  | Create React App (react-scripts 3.4.3)  |

## Prerequisites

- **Node.js 18+** (tested on Node 22). The `--openssl-legacy-provider` flag is set automatically in the npm scripts, so modern Node versions work out of the box with this older webpack-based toolchain.
- **npm** (comes with Node.js)

## Full Setup

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/React-CodePen-Clone.git
cd React-CodePen-Clone

# 2. Install dependencies
npm install

# 3. Start the development server
npm start
```

The app runs at **http://localhost:3000** and reloads automatically when you edit files.

## Available Scripts

| Command           | Description                                                   |
| ----------------- | ------------------------------------------------------------- |
| `npm start`       | Run the app in development mode with hot reload               |
| `npm run build`   | Create an optimized production build in the `build/` folder   |
| `npm test`        | Run tests in interactive watch mode                           |
| `npm run eject`   | Eject CRA config (one-way — use only if needed)               |

## Project Structure

```
React-CodePen-Clone/
├── public/
│   └── index.html          # HTML template with #root mount point
├── src/
│   ├── index.js            # Entry point — renders <App /> into #root
│   ├── index.css           # Global layout & editor pane styles
│   ├── components/
│   │   ├── App.js          # State (html/css/js), debounced preview, layout
│   │   └── Editor.js       # CodeMirror editor with expand/collapse
│   └── hooks/
│       └── useLocalStorage.js  # Persist editor values across visits
├── package.json
└── README.md
```

## How It Works

1. `App.js` holds three pieces of state — `html`, `css`, and `js` — each backed by the `useLocalStorage` hook so your work survives page refreshes.
2. A `useEffect` debounces changes by 250 ms, then composes a full document (`<html>`, `<style>`, `<script>`) into `srcDoc`.
3. The composed document is injected into a sandboxed `<iframe>`, giving you a live preview of your code.

## Deployment

Build the production bundle and host the `build/` folder on any static host (GitHub Pages, Netlify, Vercel, etc.):

```bash
npm run build
```

## License

This project is available for personal and educational use.
