# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Laseinifity** is a single-file marketing website for industrial metal 3D printing technology. The entire application lives in `index (4).html` (1,881 lines) with `hero.png` as the only asset. There is no build system, package manager, or framework — pure HTML5, CSS3, and vanilla JavaScript.

## Running Locally

```bash
python -m http.server 8000
# or
npx http-server
```

Then open `http://localhost:8000/index%20(4).html`.

## Code Organization (within index.html)

The single file is structured as:

1. **`<style>` block** — All CSS (~lines 9–1669), organized by section. CSS custom properties are defined in `:root`.
2. **`<body>`** — HTML markup for all sections: loader, custom cursor, navbar, hero, brands carousel, systems grid, stats, and video modal.
3. **`<script>` block** (~lines 1670–1879) — All JavaScript in a single IIFE plus top-level code:
   - Cursor tracking and hover expansion
   - Loader progress animation with status messages
   - Canvas-based `Particle` class (max 120 particles to cap performance cost)
   - `IntersectionObserver` for scroll-triggered `.reveal` / `.reveal-left` / `.reveal-right` classes
   - Animated stat counters
   - Parallax grid on scroll
   - Video modal toggle

## Key Concepts

### Color System (CSS Variables in `:root`)
- `--bg` / `--bg2` / `--bg3`: `#050505` → `#0f0f0f` dark backgrounds
- `--orange`: `#FF6A00`, `--orange2`: `#FF8C32` — primary accent; change these two to retheme the whole site

### Scroll-Reveal Pattern
Elements with class `.reveal`, `.reveal-left`, or `.reveal-right` start hidden and animate in when they enter the viewport. The `IntersectionObserver` at the bottom of the script block handles all three classes automatically — just add the class to any element to opt in.

### Interactive Components
- **Custom cursor** — `#cursor` (dot) + `#cursor-ring` (expanding ring) tracked via `mousemove`; ring scales up on hover over interactive elements
- **Loader** — Runs a `setInterval` (45ms) cycling through status messages, then fades out on completion
- **Particles** — `<canvas id="sparks-canvas">` with a `Particle` class using `requestAnimationFrame`; capped at 120 particles

### Button / Card Styling
Buttons use `clip-path` for clipped corners. Cards (`.system-card`, `.industry-card`, `.why-card`) show a gradient top border on hover. These patterns are used consistently — match them when adding new elements.

## Common Edits

| Task | Where to look |
|---|---|
| Nav links / CTA | `.nav-links`, `.nav-cta` in HTML |
| Hero headline | `.hero-h1` with `<span class="accent">` |
| Section titles | `.section-title` |
| Accent color | `--orange` and `--orange2` in `:root` |
| Loader speed | `setInterval` duration (~line 1695) |
| Particle behavior | `Particle` class decay/speed values (~line 1771) |
| Scroll reveal threshold | `IntersectionObserver` options (~line 1832) |

## Browser Requirements

Requires modern browser support for: CSS Grid/Flexbox, CSS `clip-path`, `backdrop-filter`, Canvas API, and `IntersectionObserver`.
