# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-file English typing practice page mimicking EdClub / TypingClub style. Pure frontend — no build tools, no dependencies.

## How to Run

```bash
open typing-practice.html
# or
python3 -m http.server 8080  # then visit http://localhost:8080/typing-practice.html
```

## Architecture

All code lives in `typing-practice.html` (HTML + inline CSS + inline JS).

### Key layout constants

- Keyboard SVG viewBox: `0 0 683.3 254`, container width 685px
- Hand SVG (`hand-both.svg` from EdClub): positioned at `height: 363px; top: -10px; left: 0; transform: translateX(55px) scale(1.55)`
- Stage default scale: **1.44×** (keyboard + hands sync-scaled together)
- Responsive breakpoints: ≤1100px → `scale(1.08)`, ≤860px → `scale(0.765)`
- Target text: **2.7rem** font, container height **4.2rem**, single line, current char always centered via `transform: translateX(...)` on `.instruction-inner`
- Stats card values: **2.2rem** font

### JavaScript structure (in-page `<script>`)

- **Text sources**: arrays for different modes (common 100 words, home row words, simple words, short sentences)
- **`renderText()`**: reuses existing `<span>` elements, only toggles `done`/`current`/`wrong` classes to avoid scroll jitter
- **`handleInput()`**: updates state + renders first (so next target key highlights), then applies correct/incorrect key styling — ordering prevents `clearKeyboardActive()` from wiping the feedback too early
- **Key feedback**: `path.active { fill: #79bbff }` (target), `path.incorrect { fill: #e97e7e }` (miss), `path.correct { stroke: #c2ea9a; stroke-width: 4 }` (hit)
- **Hand SVG**: inline, uses EdClub group IDs (`a`, `space`, `key-0`, `minus`, etc.) for finger-to-key mapping

### Testing

Playwright screenshot diff for keyboard/hand alignment:

```python
from playwright.sync_api import sync_playwright
with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page(viewport={'width': 1200, 'height': 800})
    page.goto('file:///Users/xicheng/ai/typing-practice.html')
    page.screenshot(path='screenshot.png')
    browser.close()
```
