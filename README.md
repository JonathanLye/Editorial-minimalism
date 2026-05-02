<h1 align="center">Editorial Minimalism</h1>

<p align="center">
  Warm-toned, editorial-first CSS for personal websites.
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> ·
  <a href="./docs/DESIGN_PHILOSOPHY.md">Philosophy</a> ·
  <a href="./docs/COLOR.md">Colors</a> ·
  <a href="./docs/TYPOGRAPHY.md">Typography</a> ·
  <a href="./docs/COMPONENTS.md">Components</a> ·
  <a href="./docs/MOTION.md">Motion</a> ·
  <a href="./docs/CUSTOMIZATION.md">Customization</a>
</p>

```html
<!-- One import. Two themes. -->
@import "tailwindcss";
@import "editorial-minimalism";
```

---

## Quick Start

**If you use Tailwind v4:**

```css
/* your-app.css */
@import "tailwindcss";
@import "editorial-minimalism";
```

```html
<body class="bg-neutral-50 text-neutral-800 dark:bg-bg-primary dark:text-text-secondary">
  <h1 class="font-display text-4xl">Hello</h1>
  <p class="editorial-reading">Warm, editorial typography out of the box.</p>
</body>
```

**If you don't use Tailwind:**

```html
<link rel="stylesheet" href="https://unpkg.com/editorial-minimalism/tokens.css">
<style>
  body {
    background: var(--editorial-neutral-50);
    color: var(--editorial-neutral-800);
    font-family: var(--editorial-font-body-zh);
  }
</style>
```

**Dark mode** — add `.dark` to `<html>`:

```js
document.documentElement.classList.toggle('dark')
```

---

## Palette

```
Brand (Coral)     Neutral (Warm Grey)    Gold              Dark mode
#d97757 ────      #faf9f5 ───────       #eda100 ────      #1A1714 ────
#f0b8a0 ────      #f0eee6 ───────       #f5c040 ────      #242019 ────
#e09478 ────      #e8e6dc ───────       #c88600 ────      #2E2820 ────
#c4624a ────      #c2c0b6 ───────                         #383026 ────
#a8503b ────      #8a8780 ───────
#8a3e2e ────      #5e5d59 ───────
#6b2f22 ────      #3d3d3a ───────
                  #30302e ───────
                  #222220 ───────
                  #141413 ───────
```

Full swatches: [COLOR.md](./docs/COLOR.md)

---

## What's Included

| File | Size | Requires | Gives you |
|------|------|----------|-----------|
| `index.css` | ~15 KB | Tailwind v4 | Full `@theme` + base + components + utilities |
| `tokens.css` | ~4 KB | Nothing | `--editorial-*` CSS variables |
| `tokens.json` | ~9 KB | — | Machine-readable design tokens (W3C spec) |

---

## Files

```
editorial-minimalism/
├── index.css           # Tailwind v4 theme + class library
├── tokens.css          # CSS variables (zero dependencies)
├── tokens.json         # W3C design tokens
├── docs/
│   ├── DESIGN_PHILOSOPHY.md   # Why this exists
│   ├── COLOR.md               # Full palette with usage
│   ├── TYPOGRAPHY.md          # Font stack + scale
│   ├── COMPONENTS.md          # All component classes
│   ├── MOTION.md              # Easing + reduced-motion
│   └── CUSTOMIZATION.md       # Override guide
└── examples/
    └── basic/         # Single-file HTML demo
```

---

## Why

Most personal websites are too loud. Gradients, parallax, typewriter effects, cursor trails — all at once. This is the opposite.

- One visual motif per page, not ten
- Warm paper palette, not cold grey
- Editorial typography that makes you want to read
- Animations that degrade gracefully
- Dark mode that doesn't burn your eyes

It started as the design system for [jonathanlye.com](https://jonathanlye.com). Works for any personal site, blog, or portfolio.

---

## License

MIT
