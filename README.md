# AI 智能体对话界面

从 Figma 设计稿一比一还原的 HTML/CSS 纯静态实现。

## 项目特性

✅ **完全还原设计稿** - 基于 Figma 设计精确实现
✅ **纯 HTML + CSS** - 无需构建工具，开箱即用
✅ **响应式设计** - 支持桌面端、平板端、移动端
✅ **交互动画** - 完整的悬停、聚焦、点击动画效果
✅ **本地图标** - 所有图标已下载到本地，永久可用
✅ **现代浏览器支持** - Chrome, Firefox, Safari, Edge 最新版

## 文件结构

```
ai-agent-chat/
├── index.html              # 主页面
├── css/
│   ├── reset.css          # CSS 重置样式
│   ├── variables.css      # CSS 变量定义（颜色、字体、间距等）
│   └── styles.css         # 主样式文件
├── assets/
│   └── icons/            # 本地图标文件（SVG 格式）
│       ├── logo.svg              # Logo
│       ├── more-icon.svg         # 更多图标（三个点）
│       ├── delete-icon.svg       # 删除图标
│       ├── toggle-sidebar.svg    # 侧边栏切换按钮
│       ├── arrow-right.svg       # 右箭头
│       ├── send-icon-default.svg # 发送按钮默认图标
│       └── send-icon-sent.svg    # 发送按钮发送后图标
└── README.md              # 项目说明
```

## 快速开始

### 方法 1：直接打开（推荐）

直接在浏览器中打开 `index.html` 文件即可：

```bash
open index.html
```

### 方法 2：使用本地服务器

使用 Python 快速启动本地服务器：

```bash
# Python 3
python3 -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

然后在浏览器中访问：`http://localhost:8000`

## 设计系统

### 颜色系统

| 用途 | 变量名 | 色值 |
|------|--------|------|
| 主按钮背景 | `--brand-primary` | #5765DE |
| 发送按钮背景 | `--brand-secondary` | #BDC3FF |
| 主要文字 | `--text-primary` | #222222 |
| 次要文字 | `--text-secondary` | #585C64 |
| 提示文字 | `--text-hint` | #B3B6BC |
| 白色 | `--text-white` | #FFFFFF |
| 边框 | `--border-default` | #EEF0F4 |
| 分割线 | `--border-line` | #E7E7E7 |

### 字体系统

- **标题字体**: HYYaKuHei (汉仪雅酷黑)
- **正文字体**: PingFang SC (苹方)
- **字号**: 12px / 14px / 16px / 20px
- **行高**: 18px / 22px / 32px

### 间距系统

```css
--spacing-xs: 4px;
--spacing-sm: 8px;
--spacing-md: 12px;
--spacing-lg: 16px;
--spacing-xl: 24px;
--spacing-2xl: 32px;
--spacing-3xl: 40px;
```

### 圆角系统

```css
--radius-sm: 12px;    /* 卡片、按钮 */
--radius-md: 16px;    /* 输入框 */
--radius-pill: 100px; /* 圆形按钮 */
```

## 响应式断点

| 设备类型 | 屏幕宽度 | 布局特点 |
|---------|---------|----------|
| 移动端 | < 768px | 单栏布局 + 抽屉菜单 |
| 平板端 | 768px - 1439px | 侧栏宽度 240px |
| 桌面端 | ≥ 1440px | 完整双栏布局，侧栏 288px |

## 交互功能

### 已实现的交互

1. **移动端抽屉菜单** - 点击汉堡菜单滑出侧栏
2. **按钮悬停效果** - 所有按钮都有悬停动画
3. **输入框聚焦** - 聚焦时边框高亮和阴影效果
4. **快捷问题点击** - 点击快捷问题自动填入输入框并发送
5. **新对话按钮** - 清空输入框并聚焦
6. **键盘快捷键** - 输入框按 Enter 发送消息
7. **历史对话项悬停图标** - 悬停时右侧显示操作图标
8. **历史对话删除** - 点击更多图标显示删除气泡，点击删除选项移除对话

### 控制台输出

所有交互都会在浏览器控制台输出日志，方便调试：

```javascript
// 打开浏览器控制台（F12 或 Cmd+Option+I）查看
console.log('发送消息:', userInput);
console.log('选择历史问题:', text);
console.log('选择快捷问题:', text);
```

## 自定义配置

### 修改颜色

编辑 `css/variables.css` 文件中的 CSS 变量：

```css
:root {
  --brand-primary: #5765DE;  /* 修改主题色 */
  --brand-secondary: #BDC3FF; /* 修改次要色 */
  /* ... 其他颜色 */
}
```

### 修改字体

如果系统中没有 HYYaKuHei 字体，可以修改 `css/variables.css`：

```css
:root {
  --font-title: "你的字体名称", -apple-system, BlinkMacSystemFont, "PingFang SC", sans-serif;
}
```

### 调整侧栏宽度

```css
:root {
  --sidebar-width: 288px;  /* 桌面端侧栏宽度 */
}
```

## 浏览器兼容性

| 浏览器 | 版本要求 |
|--------|----------|
| Chrome | 最新版 ✅ |
| Safari | 最新版 ✅ |
| Firefox | 最新版 ✅ |
| Edge | 最新版 ✅ |

## 功能扩展

当前版本是纯静态实现，如需添加实际功能：

### 1. 连接后端 API

```javascript
async function sendMessage(message) {
  const response = await fetch('/api/chat', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ message })
  });
  return response.json();
}
```

### 2. 添加消息历史存储

```javascript
// 使用 localStorage 存储对话历史
localStorage.setItem('chatHistory', JSON.stringify(messages));
```

### 3. 集成 AI 服务

```javascript
// 示例：接入 OpenAI API
async function chatWithAI(message) {
  const response = await fetch('https://api.openai.com/v1/chat/completions', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${API_KEY}`
    },
    body: JSON.stringify({
      model: 'gpt-4',
      messages: [{ role: 'user', content: message }]
    })
  });
  return response.json();
}
```

## 设计稿来源

- **Figma 文件**: [AI生意管家 - 智能体对话界面](https://www.figma.com/design/OATZo2lgRAeh45rVV4g56h/...)
- **节点 ID**:
  - 侧栏: 651:13355
  - 对话区: 651:13382
  - 输入区: 651:13822

## 开发说明

### CSS 架构

- **reset.css** - 基础样式重置，确保跨浏览器一致性
- **variables.css** - 设计系统变量，统一管理颜色、字体、间距
- **styles.css** - 组件样式，按功能模块组织

### 命名规范

- 使用 BEM 风格命名（Block__Element--Modifier）
- 示例: `.sidebar-logo__icon`, `.btn-new-chat:hover`

### 无障碍支持

- 所有按钮都有 `aria-label` 属性
- 支持 Tab 键导航
- 焦点状态有清晰的视觉反馈

## 性能优化建议

1. **图标优化** - 当前使用内联 SVG，如需优化可考虑 SVG Sprite
2. **字体加载** - 建议使用 `font-display: swap` 优化字体加载
3. **图片懒加载** - 如添加图片功能，使用 `loading="lazy"`
4. **CSS 压缩** - 生产环境建议压缩 CSS 文件

## 故障排查

### 样式未生效

1. 检查 CSS 文件路径是否正确
2. 确认浏览器缓存（尝试强制刷新：Cmd+Shift+R）
3. 检查浏览器控制台是否有错误

### 移动端菜单无法打开

1. 检查 JavaScript 是否正确加载
2. 确认没有其他脚本冲突
3. 检查浏览器控制台是否有错误

### 字体显示不正确

1. 确认系统中安装了 HYYaKuHei 字体
2. 或者在 `variables.css` 中更换为系统可用字体

## 许可证

MIT License

## 更新日志

### v1.0.0 (2025-03-17)

- ✅ 完成基础结构搭建
- ✅ 实现侧栏组件
- ✅ 实现对话区域
- ✅ 实现输入区域
- ✅ 实现响应式布局
- ✅ 实现交互动画效果
- ✅ 完成基础 JavaScript 交互

---

**开发者**: Claude Code
**最后更新**: 2025-03-17
