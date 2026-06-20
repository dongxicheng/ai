# Agent Notes

## Project Overview

单文件英文打字练习页面，仿 [EdClub / TypingClub](https://www.edclub.com) 风格。
所有代码都在 `typing-practice.html` 中，纯前端实现，无构建工具。

## Project Layout

```
/Users/xicheng/ai/
├── typing-practice.html   <- 主应用（HTML + CSS + JS）
├── README.md              <- 用户说明文档
└── AGENTS.md              <- 本文件
```

## Technology Stack

- HTML5
- CSS3
- 原生 JavaScript

## How to Run

直接用浏览器打开 `typing-practice.html`：

```bash
open typing-practice.html
```

或使用任意静态文件服务器：

```bash
python3 -m http.server 8080
# 然后访问 http://localhost:8080/typing-practice.html
```

## Code Style

- 单文件应用，HTML/CSS/JS 内联在一起。
- CSS 使用常规类名，键盘 SVG 使用 `ek*` 前缀，手型 SVG 使用 `st*` 前缀（来自 EdClub 资源）。
- JavaScript 函数定义在页面底部 `<script>` 中。

## Key Implementation Details

- 键盘 SVG 视图：`viewBox="0 0 683.3 254"`，容器宽度 **685px**。
- 手型 SVG 来自 EdClub `hand-both.svg`，内联在页面中，ID 直接使用 EdClub 的 group ID（如 `a`、`space`、`key-0`、`minus` 等）。
- 手型全局定位：`height: 363px; top: -10px; left: 0; transform: translateX(55px) scale(1.55);`
- 目标文字单行显示并平滑滚动：`.instruction-inner` 使用 `transform: translateX(...)` 过渡动画。
- 当前目标键高亮：`path.active { fill: #79bbff; }`，错误反馈：`path.incorrect { fill: #e97e7e; }`，正确反馈：`path.correct { stroke: #c2ea9a; }`。

## Testing

可使用 Playwright 打开页面并截图验证键盘/手型对齐：

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page(viewport={'width': 1200, 'height': 700})
    page.goto('file:///Users/xicheng/ai/typing-practice.html')
    page.screenshot(path='screenshot.png')
    browser.close()
```
