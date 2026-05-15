# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目

Markdown 编辑器 Pro — 双版本（在线版 + 离线版），支持实时预览、8 种主题、文件系统访问。

## 文件

| 文件 | 大小 | 说明 |
|------|------|------|
| `index.html` | ~105KB | 在线版，依赖 CDN |
| `offline.html` | ~105KB | 离线版，使用本地 lib/ 目录的库文件 |
| `lib/` | ~5.4MB | 离线版依赖库（marked.js, highlight.js, MathJax, Mermaid） |

## 运行

- 直接双击对应 HTML 文件用浏览器打开
- 在线版需联网加载 CDN 资源
- 离线版无需网络

## 代码结构

两个文件均为单文件 HTML 应用，结构类似：

| 区域 | 作用 |
|------|------|
| CSS 变量 | 8 种主题配色（light/dark/night/eyecare/warm/blue/purple/pink） |
| 工具栏 CSS | 按钮、主题切换器、视图模式、字体大小控件 |
| 编辑器 CSS | 行号、编辑区、预览区、滚动条 |
| 面板 CSS | 侧边栏（目录导航）、历史面板、查找替换栏 |
| HTML 结构 | 工具栏、编辑器主体、状态栏、侧边栏、弹窗 |
| JS 状态 | 全局变量、撤销栈、查找状态 |
| 初始化 | init() 配置 marked/mermaid、加载存储、绑定事件 |
| 核心功能 | 撤销重做、查找替换、主题切换、视图模式 |
| 存储系统 | IndexedDB + localStorage + File System Access API |
| 文件操作 | 双文件交替保存、导入导出 |
| 侧边栏 | 目录解析、跳转定位、高亮动画 |

## 关键函数

| 函数 | 作用 |
|------|------|
| `init()` | 初始化应用，加载配置和存储数据 |
| `renderPreview()` | 解析 Markdown 并渲染预览 |
| `saveToStorage()` | 保存到 IndexedDB + localStorage |
| `loadFromStorage()` | 从文件系统 → IndexedDB → localStorage 依次尝试加载 |
| `openOrCreateFile()` | 打开文件选择器，设置主文件句柄 |
| `saveCurrentFile()` | 双文件交替保存（主文件/备份文件） |
| `autoSaveToFile()` | 自动保存到文件系统 |
| `updateToc()` | 解析标题生成目录 |
| `jumpToLine(lineNumber)` | 跳转到指定行并高亮 |
| `insertFormat(type)` | 插入 Markdown 格式 |

## 存储机制（三层保险）

1. **File System Access API**：双文件交替写入（主文件 + 备份文件）
2. **IndexedDB**：大容量本地存储，存储文件句柄和编辑器内容
3. **localStorage**：同步备份，确保 beforeunload 时不丢数据

## 离线版特有

- 使用本地 `lib/` 目录的库文件，功能与在线版完全一致
- 支持数学公式（MathJax）、流程图（Mermaid）、完整语法高亮（highlight.js）
- 携带整个 `MarkdownEditor/` 文件夹即可在任意电脑离线使用

## 快捷键

| 快捷键 | 功能 |
|--------|------|
| Ctrl+Z | 撤销 |
| Ctrl+Y / Ctrl+Shift+Z | 重做 |
| Ctrl+F | 查找 |
| Ctrl+B | 粗体 |
| Ctrl+I | 斜体 |
| Ctrl+K | 链接 |
| Ctrl+S | 保存 |
| Ctrl+` | 代码块 |
| Ctrl+1-6 | 标题 |
| Ctrl+\\ | 切换侧边栏 |
| F11 | 切换视图 |
