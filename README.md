# Markdown 编辑器 Pro

一款功能完善的 Markdown 编辑器，支持实时预览、8 种主题、双文件交替保存。

## 两个版本

| 版本 | 文件 | 网络 | 说明 |
|------|------|------|------|
| 在线版 | `index.html` | 需要 | CDN 加载依赖库 |
| 离线版 | `offline.html` + `lib/` | 不需要 | 本地库文件，完全离线运行 |

离线版使用本地 `lib/` 目录中的库文件（marked.js、highlight.js、MathJax、Mermaid），功能与在线版完全一致。

## 功能特性

### 编辑增强
- 撤销/重做（Ctrl+Z / Ctrl+Y）
- 查找替换（Ctrl+F，支持正则表达式）
- 行号显示 + 当前行高亮
- 自动括号补全
- Tab 缩进 / Shift+Tab 反缩进

### Markdown 扩展
- 标题（H1-H6）
- 粗体、斜体、删除线
- 有序/无序列表、任务列表
- 代码块（支持语法高亮）
- 表格
- 链接、图片
- 引用块
- 分割线
- 数学公式（LaTeX 语法）
- Mermaid 流程图

### 界面功能
- 8 种主题：浅色、深色、深夜、护眼、暖色、海洋、紫色、粉色
- 3 种视图模式：分屏、仅编辑、仅预览
- 左侧目录导航面板
- 版本历史面板
- 字体大小调节（12-22px）
- 状态栏显示字符数、行数、词数、阅读时间

### 数据安全
- 双文件交替保存（防止浏览器崩溃导致数据丢失）
- IndexedDB 大容量存储
- localStorage 同步备份
- 30 秒定时自动保存
- 页面关闭前自动保存
- 标签页切换时自动保存

### 文件操作
- 打开/创建本地文件（File System Access API）
- 导入 .md / .txt 文件
- 导出为 .md 文件
- 复制内容到剪贴板
- 拖拽文件到窗口打开

## 使用方法

### 基本操作

1. 双击 `index.html`（在线版）或 `offline.html`（离线版）打开
2. 在左侧编辑区输入 Markdown 内容
3. 右侧预览区实时显示渲染结果

### 打开本地文件

1. 点击侧边栏「打开/创建文件」或状态栏文件名
2. 在弹出的文件选择器中选择 .md 文件
3. 编辑后自动保存到原文件（双文件交替）

### 目录导航

1. 点击左上角菜单按钮打开侧边栏
2. 目录自动从文档标题生成
3. 点击标题跳转到对应位置（编辑器和预览区同步）

### 查找替换

1. 按 Ctrl+F 打开查找栏
2. 输入关键词，支持正则表达式和大小写匹配
3. 点击「替换」或「全部替换」

### 版本历史

1. 点击工具栏时钟图标打开历史面板
2. 显示最近 30 次保存记录
3. 点击任意版本可恢复

## 快捷键

| 快捷键 | 功能 |
|--------|------|
| Ctrl+Z | 撤销 |
| Ctrl+Y / Ctrl+Shift+Z | 重做 |
| Ctrl+F | 查找 |
| Ctrl+H | 替换 |
| Ctrl+B | 粗体 |
| Ctrl+I | 斜体 |
| Ctrl+K | 插入链接 |
| Ctrl+S | 保存 |
| Ctrl+` | 代码块 |
| Ctrl+1~6 | 插入标题 |
| Ctrl+\\ | 切换侧边栏 |
| F11 | 切换编辑/分屏视图 |

## 主题预览

| 主题 | 风格 |
|------|------|
| 浅色 | 白色背景，蓝色强调 |
| 深色 | 深紫背景，蓝色强调 |
| 深夜 | 纯黑背景，紫色强调 |
| 护眼 | 浅绿背景，绿色强调 |
| 暖色 | 米黄背景，橙色强调 |
| 海洋 | 浅蓝背景，蓝色强调 |
| 紫色 | 淡紫背景，紫色强调 |
| 粉色 | 淡粉背景，粉色强调 |

## 技术实现

### 依赖库
- [marked.js](https://github.com/markedjs/marked) — Markdown 解析
- [highlight.js](https://github.com/highlightjs/highlight.js) — 代码语法高亮
- [MathJax](https://www.mathjax.org/) — 数学公式渲染
- [Mermaid](https://mermaid-js.github.io/) — 流程图渲染

### 在线版 vs 离线版
- 在线版：从 CDN 加载上述库
- 离线版：从本地 `lib/` 目录加载，功能完全一致

### 存储
- File System Access API — 本地文件读写
- IndexedDB — 大容量本地存储
- localStorage — 轻量级备份

## 浏览器兼容性

- Chrome / Edge 86+（完整支持 File System Access API）
- Firefox 78+（不支持 File System Access API，降级到 IndexedDB）
- Safari 14+（不支持 File System Access API，降级到 IndexedDB）
