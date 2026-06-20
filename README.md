# 英文打字练习

一个仿 [EdClub / TypingClub](https://www.edclub.com) 风格的英文打字练习页面，打开浏览器即可使用。

## 文件

- `typing-practice.html` — 单文件应用，包含 HTML、CSS 和 JavaScript。

## 功能

- **多种练习模式**：常用 100 词、Home Row 单词、简单英文单词、短句练习。
- **实时手型提示**：根据当前要按的键，显示对应的手指姿势（复用 EdClub 的 `hand-both.svg` 手型资源）。
- **当前键高亮**：键盘上目标按键以蓝色高亮，按错时以红色反馈，按对时以绿色描边反馈。
- **单行滚动文本**：目标文字单行显示，当前字符居中，输入后平滑向左滚动。
- **实时统计**：正确率、错误数、WPM。

## 使用方式

直接用浏览器打开 `typing-practice.html` 即可开始练习。

```bash
open typing-practice.html
```

或把文件拖到浏览器窗口中。

## 键盘与手型对齐

键盘布局和手型图完全参照 EdClub 实现：

- 键盘容器宽度为 **685px**（与 EdClub 一致）。
- 手型图使用 EdClub 的 `hand-both.svg`，全局定位参数为：
  - `height: 363px`
  - `top: -10px; left: 0`
  - `transform: translateX(55px) scale(1.55)`

## 技术说明

- 纯前端实现，无后端、无构建步骤。
- 使用原生 JavaScript 处理键盘事件和渲染。
- 使用 Playwright 进行了渲染与对齐测试。
