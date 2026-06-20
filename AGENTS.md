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

### 键盘与手型

- 键盘 SVG 视图：`viewBox="0 0 683.3 254"`。
- 手型 SVG 来自 EdClub `hand-both.svg`，内联在页面中，ID 直接使用 EdClub 的 group ID（如 `a`、`space`、`key-0`、`minus` 等）。
- 手型原始定位：`height: 363px; top: -10px; left: 0; transform: translateX(55px) scale(1.55);`（默认 `transform-origin`，即中心缩放）。
- 舞台 `.keyboard-stage` 默认缩放：**1.44 倍**，使键盘与手型同步放大，接近一页高度。
- 响应式缩放：
  - `max-width: 1100px` → `scale(1.08)`
  - `max-width: 860px` → `scale(0.765)`

### 目标文字

- 单行显示，容器 `overflow: hidden`。
- 当前字符始终居中，通过 `.instruction-inner` 的 `transform: translateX(...)` 实现平滑滚动。
- `renderText()` 会复用已有 span，只更新 `done` / `current` 类，避免滚动时跳变。
- 字号为 **2.7rem**，容器高度 **4.2rem**。

### 按键反馈

- 当前目标键：`path.active { fill: #79bbff; }`，对应文字：`text.active { opacity: 1; fill: #ffffff; }`
- 按错：`path.incorrect { fill: #e97e7e; }`
- 按对：`path.correct { stroke: #c2ea9a; stroke-width: 4; }`
- `handleInput()` 先更新状态并渲染（显示新的目标键高亮），再对刚按的键添加正确/错误样式，避免被 `clearKeyboardActive()` 立即清掉。

### 统计

- 统计卡片位于顶部栏左侧，模式选择和重放按钮在右侧。
- 统计数值字号：**2.2rem**。

## Testing

可使用 Playwright 打开页面并截图验证键盘/手型对齐：

```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page(viewport={'width': 1200, 'height': 800})
    page.goto('file:///Users/xicheng/ai/typing-practice.html')
    page.screenshot(path='screenshot.png')
    browser.close()
```
