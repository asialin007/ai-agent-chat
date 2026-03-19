# CLAUDE.md

AI 生意管家 - 智能对话界面项目指南

## 项目概述

这是一个 AI 智能体对话界面，用于生意诊断和数据分析。用户可以通过自然语言与 AI 助手交互，查询数据指标、获取生意分析等。

## 技术栈

- **前端框架**: 原生 HTML + CSS + JavaScript
- **CSS 架构**: CSS Variables + BEM 命名规范
- **设计工具**: Figma
- **图标**: SVG 格式，本地存储

## 目录结构

```
ai-agent-chat/
├── index.html              # 主页面
├── CLAUDE.md               # 项目指南（本文件）
├── css/
│   ├── variables.css       # 设计系统变量（颜色、字体、间距等）
│   ├── reset.css           # CSS 重置样式
│   └── styles.css          # 主样式文件
└── assets/
    └── icons/              # SVG 图标资源
```

## 设计系统

### 颜色系统

项目使用 CSS Variables 定义设计系统，所有颜色变量定义在 `css/variables.css`：

**品牌色**
- `--brand-primary: #5765DE` - 主品牌色（按钮、链接）
- `--brand-secondary: #BDC3FF` - 次品牌色
- `--brand-hover: #4A55C7` - 悬停状态

**文本色**
- `--text-primary: #222222` - 主要内容、大标题
- `--text-secondary: #585C64` - **次要内容、大段说明** ⭐
- `--text-hint: #B3B6BC` - 输入提示
- `--text-white: #FFFFFF` - 白色文本

**使用规则**
```css
/* ✅ 正确：使用设计系统变量 */
.welcome__subtitle {
  color: var(--text-secondary);
}

/* ❌ 错误：硬编码颜色值 */
.welcome__subtitle {
  color: #585C64;
}
```

### 字体系统

**字体族**
- 标题字体: `"HYYaKuHei", -apple-system, BlinkMacSystemFont, "PingFang SC", sans-serif`
- 正文字体: `"PingFang SC", -apple-system, BlinkMacSystemFont, sans-serif`

**字号**
- `--font-size-sm: 12px` - 小字号
- `--font-size-base: 14px` - 正文 ⭐
- `--font-size-lg: 16px` - 小标题
- `--font-size-xl: 20px` - 大标题

**行高**
- `--line-height-sm: 18px`
- `--line-height-base: 22px` - 正文行高 ⭐
- `--line-height-lg: 32px`

### 间距系统

使用标准间距变量，保持一致性：
- `--spacing-sm: 8px`
- `--spacing-md: 12px`
- `--spacing-lg: 16px`
- `--spacing-xl: 24px`

### 圆角系统

- `--radius-sm: 12px` - 卡片、按钮
- `--radius-md: 16px` - 输入框
- `--radius-pill: 100px` - 圆形按钮

## 开发规范

### CSS 命名规范

项目使用 **BEM (Block Element Modifier)** 命名规范：

```css
/* Block */
.chat-messages { }

/* Element */
.chat-messages__bubble { }

/* Modifier */
.user-message__bubble--active { }
```

### 响应式断点

```css
/* 移动端 */
@media (max-width: 767px) { }

/* 平板端 */
@media (min-width: 768px) and (max-width: 1439px) { }

/* 桌面端 - 默认样式 */
```

### 消息气泡对齐规则

**桌面端**
- `.chat-messages` 左右 padding: `0`
- 消息气泡依赖 `.chat-flow` 的 `padding: 0 4px`
- 输入框左侧距离: 24px + 16px + 12px = 52px

**平板端**
- `.chat-flow` padding: `0 20px`
- `.chat-messages` padding: `20px 0`

**移动端**
- `.chat-flow` padding: `0 16px`
- `.chat-messages` padding: `20px 0`

### CSS 版本管理

每次修改样式后必须：
1. 更新 `index.html` 中的版本号：`styles.css?v=X.XX`
2. 在 `styles.css` 末尾添加更新注释

```css
/* 最后更新: YYYY-MM-DD HH:MM - 修改说明 */
```

## 布局结构

### 主要组件

1. **侧边栏 (`.sidebar`)**
   - 宽度: 288px (桌面端)
   - 可收起/展开
   - 包含：Logo、新对话按钮、历史问题列表

2. **对话区域 (`.chat-area`)**
   - 顶栏 (`.chat-header`)
   - 对话流 (`.chat-flow`)
     - 欢迎语容器 (`.welcome-container`)
     - 消息列表 (`.chat-messages`)
   - 输入区域 (`.input-area`)

3. **消息气泡**
   - 用户消息 (`.user-message`) - 右对齐，紫色背景
   - 机器人消息 (`.thinking-message`) - 左对齐，边框样式

## 关键交互

### 快捷问题点击
- 点击后直接发送消息
- **不**自动聚焦输入框

```javascript
quickQuestionCards.forEach(card => {
  card.addEventListener('click', function() {
    const text = this.querySelector('.quick-question-card__text').textContent;
    chatInput.value = text;
    // 自动发送（不聚焦输入框）
    sendMessage();
  });
});
```

### 历史对话管理
- 悬停显示删除图标
- 点击显示删除气泡
- 确认后删除（带动画）

## Figma 设计集成

### 设计稿链接
主设计稿: `https://www.figma.com/design/OATZo2lgRAeh45rVV4g56h/`

### 使用 Figma MCP 工具

1. **获取设计上下文**
```bash
# 使用 Figma MCP 获取节点设计
mcp__figma__get_design_context(fileKey="...", nodeId="...")
```

2. **提取颜色值**
- 从 Figma 设计稿中提取的颜色值
- 立即同步到 `css/variables.css`
- 使用语义化变量名（如 `--text-secondary`）

3. **验证设计实现**
- 使用 `mcp__figma__get_screenshot` 获取设计稿截图
- 对比实际实现与设计稿

## 常见问题

### Q: 为什么消息气泡没有和输入框对齐？

A: 检查以下几点：
1. `.chat-messages` 的左右 padding 是否正确
2. 消息气泡的 `max-width` 是否为 `100%`
3. 父容器的 padding 是否计算正确

### Q: 如何添加新的设计变量？

A: 在 `css/variables.css` 中定义，遵循命名规范：
```css
--功能-层级: 值;
/* 例如 */
--text-tertiary: #8A8E95;
```

### Q: CSS 版本号有什么用？

A: 用于浏览器缓存控制。每次修改样式后递增版本号，确保用户获取最新样式。

## 最近更新

### 2025-03-18
- ✅ 修复消息气泡与输入框对齐问题
- ✅ 将 `.chat-messages` 左右 padding 改为 0
- ✅ 消息气泡 `max-width` 从 70% 改为 100%
- ✅ 统一使用设计系统变量 `--text-secondary`
- ✅ 添加 `.welcome__subtitle` 样式
- ✅ 移除快捷问题点击时的输入框聚焦
- ✅ 创建 CLAUDE.md 项目指南

## 维护者

- 开发: Claude Code
- 设计: Figma

---

**最后更新**: 2025-03-18
**版本**: v1.0
