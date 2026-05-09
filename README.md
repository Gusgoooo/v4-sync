# v4-sync 🚀

**The leanest way to synchronize Design Tokens with Tailwind CSS v4.**

`v4-sync` is a lightweight CLI tool designed to bridge the gap between design definitions and production code. It transforms your `tokens.json` directly into a Tailwind v4 `@theme` block, enabling a **Single-Hop Architecture**.

---

## 🔴 The Problem: The "3-Hop" Maze

Traditional design token pipelines are overly complex, especially for AI-assisted development:

```text
tokens.json → CSS :root → tailwind.config.js → Tailwind Class
```

This creates redundancy and confuses AI tools like Cursor or Copilot with multiple layers of abstraction.

## 🟢 The Solution: Single-Hop Architecture

`v4-sync` leverages the CSS-first nature of Tailwind v4 to simplify the chain:

```text
tokens.json → design-tokens.generated.css (@theme) → Tailwind Class
```

---

## Key Features

| | |
| --- | --- |
| ⚡ **Zero JS Config** | Ditch `tailwind.config.js` and embrace pure CSS-driven themes. |
| 🤖 **AI-Native** | Drastically reduces AI hallucinations by providing a clear, direct context for tokens. |
| 🌓 **Automatic Dark Mode** | Built-in logic to handle semantic dark mode overrides seamlessly. |
| 🧩 **Native Opacity Support** | Fully compatible with Tailwind v4's color decomposition (e.g. `bg-primary/50` works out of the box). |

---

## Quick Start

### 1. Installation

```bash
npm install -g v4-sync
```

Or use locally after cloning:

```bash
npm install
npx v4-sync --help
```

### 2. Define your `tokens.json`

`v4-sync` follows a simple nesting convention. Keys are automatically mapped to CSS variable names (e.g. `color.primary` → `--color-primary`).

```json
{
  "color": {
    "primary": "#000000",
    "background": "#ffffff"
  },
  "spacing": {
    "sm": "12px",
    "md": "20px"
  },
  "dark": {
    "color": {
      "primary": "#dcdcdc",
      "background": "#000000"
    }
  }
}
```

### 3. Sync

```bash
v4-sync tokens.json ./styles/design-tokens.generated.css
```

Flag form (equivalent when you prefer explicit options):

```bash
v4-sync -i tokens.json -o ./styles/design-tokens.generated.css
```

Omit paths to use defaults: read `tokens.json` in the current directory and write `tokens.theme.css`.

```bash
v4-sync
```

### 4. Import in CSS

Import the generated file in your main CSS entry point:

```css
@import "tailwindcss";
@import "./design-tokens.generated.css";

/* Usage: <div class="bg-primary p-sm"></div> */
```

---

## Why v4-sync?

| Feature | Legacy 3-Hop | v4-sync (Single-Hop) |
| --- | --- | --- |
| **Maintenance** | 3+ files (JSON, CSS, JS) | 1 source (`tokens.json`) |
| **Debugging** | Trace through 3 layers | Direct value lookup |
| **AI Reliability** | Moderate (abstraction hallucinations) | Maximum (clear context) |
| **Opacity path** | Manual RGB/HSL splitting | Native (Tailwind v4 color handling) |

---

## Contributing

We welcome contributions to make Tailwind v4 engineering even more efficient. If you have ideas for better token mapping, open an issue or submit a PR.

---

## License

[MIT](LICENSE)

---

[简体中文](README.zh-CN.md)
