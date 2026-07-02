# HTML Design System

生成用户洞察报告时，必须输出完整、自包含 HTML。CSS 写在 `<style>` 内，不依赖外部 CDN、图片或字体。

## 强制风格

- Dark mode SaaS dashboard
- Glassmorphism 轻玻璃拟态
- Neon gradient 紫/蓝/粉
- Card-based layout
- 数据密度足够高，避免落地页空洞化

## 页面结构

```text
Hero Section -> Metrics Cards -> Feature Grid (Skill模块) -> Workflow Section -> Output Preview -> CTA Section
```

每个 Section 都必须出现，且顺序不能改变。

## 颜色

```css
:root {
  --bg: #0B0F1A;
  --bg-alt: #0E1117;
  --gradient: linear-gradient(135deg, #6C5CE7 0%, #00D2FF 48%, #FF4ECD 100%);
  --card: rgba(255,255,255,0.06);
  --border: rgba(255,255,255,0.08);
  --text: rgba(255,255,255,0.92);
  --muted: rgba(255,255,255,0.62);
  --soft: rgba(255,255,255,0.12);
}
```

允许使用少量辅助色，但页面主视觉必须保持深色背景与紫/蓝/粉霓虹渐变。

## 组件规范

### Card

```css
.card {
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 20px;
  box-shadow: 0 24px 80px rgba(0,0,0,0.35), 0 0 40px rgba(108,92,231,0.08);
  backdrop-filter: blur(18px);
  transition: transform .25s ease, border-color .25s ease, box-shadow .25s ease;
}
.card:hover {
  transform: translateY(-4px);
  border-color: rgba(0,210,255,0.28);
  box-shadow: 0 28px 90px rgba(0,0,0,0.45), 0 0 44px rgba(255,78,205,0.12);
}
```

### Button

```css
.btn {
  background: var(--gradient);
  color: #fff;
  border: 0;
  border-radius: 999px;
  box-shadow: 0 0 28px rgba(0,210,255,0.24);
}
```

### Icon + Title + Description

所有核心模块卡片使用：

```html
<div class="module-card card">
  <div class="icon">...</div>
  <h3>...</h3>
  <p>...</p>
</div>
```

Icon 可以使用纯文本符号、CSS 圆形标识或内联 SVG。不要依赖外部图标库。

## 布局细则

- 页面最大宽度建议 `1180-1280px`，居中。
- Section 间距建议 `72-96px`。
- Metrics Cards 使用响应式 grid，桌面 4-6 列，移动端 1-2 列。
- Feature Grid 桌面 3-4 列，移动端 1 列。
- Workflow 可用 step cards 或 timeline，不要只写纯列表。
- Output Preview 用表格、排行、矩阵、路径条或标签云组合呈现。
- CTA Section 用独立高亮区块，包含 3-4 个下一步动作。

## HTML 交付要求

- 输出从 `<!DOCTYPE html>` 开始，到 `</html>` 结束。
- 必须包含 `<meta name="viewport" content="width=device-width, initial-scale=1.0">`。
- CSS 必须自包含在 `<style>`。
- 可以使用少量 JS 增强交互，但不是必需。
- 不要输出解释性前言，除非用户要求。
- 不要使用外部资源链接。
- 移动端不得出现横向溢出。
