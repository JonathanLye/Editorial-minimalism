# Typography

中英双语字体体系。英文标题用衬线，中文正文用手写楷体，UI 文字用无衬线。

---

## Font Stacks

| Role | Variable | Stack |
|------|----------|-------|
| Display (headings) | `--editorial-font-display` | `'Source Serif 4', 'Noto Serif SC', Georgia, 'Times New Roman', serif` |
| Serif body | `--editorial-font-serif` | `'Source Serif 4', Georgia, 'Times New Roman', serif` |
| UI / sans | `--editorial-font-sans` | `'Geist Sans', 'Inter', -apple-system, BlinkMacSystemFont, sans-serif` |
| Chinese body | `--editorial-font-body-zh` | `'LXGW WenKai', 'PingFang SC', 'Hiragino Sans GB', 'Microsoft YaHei', sans-serif` |
| Mono | `--editorial-font-mono` | `'Geist Mono', 'Fira Code', Consolas, monospace` |

### Loading (Google Fonts + jsDelivr)

```html
<!-- Source Serif 4 -->
<link href="https://fonts.googleapis.com/css2?family=Source+Serif+4:ital,opsz,wght@0,8..60,400;0,8..60,600;1,8..60,400&display=swap" rel="stylesheet">

<!-- Geist Sans & Mono -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/font/geist-sans/style.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/geist@1.3.1/dist/font/geist-mono/style.css">

<!-- LXGW WenKai (Chinese) -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@chinese-fonts/lxgwwenkai/dist/LXGWWenKai-Regular/result.css">
```

不加载 Geist Sans 也不报错——fallback 是 `Inter, -apple-system`，和绝大数操作系统匹配。

---

## Type Scale

所有字号在 `--editorial-text-*` 变量中，Tailwind v4 `@theme` 映射后可使用 `text-xs` 等 Utility Class。

| Token | Size | Line-Height | Tailwind Class | Usage |
|-------|------|-------------|----------------|-------|
| `text-xs` | `0.75rem` (12px) | 1.5 | `text-xs` | editorial-meta、badge、小字 |
| `text-sm` | `0.875rem` (14px) | 1.6 | `text-sm` | 导航、按钮、摘要 |
| `text-base` | `1rem` (16px) | 1.7 | `text-base` | 正文（body 默认） |
| `text-lg` | `1.125rem` (18px) | 1.6 | `text-lg` | Hero 引导文字 |
| `text-xl` | `1.25rem` (20px) | 1.5 | `text-xl` | H4、卡片标题 |
| `text-2xl` | `1.5rem` (24px) | 1.4 | `text-2xl` | H3 |
| `text-3xl` | `1.875rem` (30px) | 1.2 | `text-3xl` | H2 |
| `text-4xl` | `clamp(2rem, 1.5rem + 2.5vw, 3rem)` | 1.08 | `text-4xl` | H1、页面标题 |
| `text-5xl` | `clamp(2.5rem, 2rem + 3vw, 4rem)` | 1.0 | `text-5xl` | Hero 大标题 |
| `text-6xl` | `clamp(3rem, 2rem + 4vw, 5rem)` | 1.0 | `text-6xl` | 大字 Hero |
| `text-7xl` | `clamp(3.5rem, 2rem + 5vw, 6rem)` | 0.95 | `text-7xl` | 最大展示字号 |

`text-4xl` 到 `text-7xl` 使用 `clamp()` 流式缩放，不需要 breakpoint。最小字体在移动端不溢出，最大字体在大屏上有冲击力。

---

## Editorial Reading

文章正文容器。用它的页面不需要自己调排版。

```html
<article class="editorial-reading">
  <p>...</p>
</article>
```

- 最大宽度：`46rem` (736px)
- 字号：`clamp(1.03rem, 0.96rem + 0.26vw, 1.12rem)` — 比 base 稍大
- 行高：**1.9** — 宽松的文字间距
- 段落间距：`1.1em` margin-block
- Blockquote：左边 `2px solid brand-500`，背景 tint 5% coral
- 图片：`display: block` + `margin-inline: auto`

---

## Heading Hierarchy

```css
h1, h2, h3, h4, h5, h6 {
  font-family: var(--font-display);     /* Source Serif 4 */
  font-weight: 600;
  line-height: 1.2;
  letter-spacing: -0.02em;              /* 轻微收紧字距 */
}
```

h1 到 h6 共用 `letter-spacing: -0.02em`。这是在模仿印刷体的字距微调——浏览器默认的 `normal` 对于衬线标题来说太松了。

---

## Editorial Meta / Eyebrow

用于日期、分类、页面 breadcrumb 等次要信息：

```css
.editorial-meta {
  font-size: 0.75rem;        /* text-xs */
  letter-spacing: 0.12em;    /* 宽松字距 */
  text-transform: uppercase;
  color: var(--neutral-400); /* 刻意低对比度 */
}
```

不要在这些元素上使用 `font-bold` 或 `font-semibold`。它们的低存在感是设计的一部分。

---

## Dark Mode

| 元素 | Light | Dark |
|------|-------|------|
| h1-h6 color | `neutral-900` `#141413` | `text-primary` `#F5F1E8` |
| body color | `neutral-800` `#222220` | `text-secondary` `#A89B85` |
| body bg | `neutral-50` `#faf9f5` | `bg-primary` `#1A1714` |
| 链接 | `#141413` → `#d97757` | `brand-300` → `brand-200` |
