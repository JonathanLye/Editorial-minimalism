# Components

每个组件一个代码块 + 一句话说明。亮/暗双模式，所有色值通过 CSS 变量控制。

---

## Layout

### `.layout-shell`

页面主容器，最大宽度 80rem，两侧留白。

```html
<div class="layout-shell">
  <!-- content -->
</div>
```

移动端留白 `calc(100% - 2.5rem)`，桌面 `calc(100% - 4rem)`，自动居中。

### `.layout-reading`

窄版阅读容器，最大宽度 46rem，居中。

```html
<article class="layout-reading">
  <!-- long-form content -->
</article>
```

---

## Page Header

一组组合类：`page-header` + `page-eyebrow` + `page-title` + `page-lead`。

```html
<header class="page-header">
  <span class="page-eyebrow">Since 2024</span>
  <h1 class="page-title">Article Title</h1>
  <p class="page-lead">Two-sentence summary that keeps people scrolling.</p>
</header>
```

- `page-header`：顶部大间距 padding，底部一条淡边框
- `page-eyebrow`：text-xs，uppercase，字母间距 0.12em，低对比度
- `page-title`：`clamp(2rem, 5vw, 2.75rem)` 流式字号，serif 显示
- `page-lead`：42rem 宽度限制，neutral-500 减弱对比

---

## Surface

### `.surface-panel`

```html
<div class="surface-panel p-8">
  <!-- subtle glass panel -->
</div>
```

亮色：`rgba(240, 238, 230, 0.76)` 背景 + `backdrop-filter: blur(2px)`。暗色：近乎纯黑的 `rgba(255,255,255,0.035)`。悬停时边框从不透明 25% 加深到 45%。

### `.card`

```html
<article class="card">
  <h3>Title</h3>
  <p>...</p>
</article>
```

白色背景，`rounded-xl`，淡边框。暗色用 `bg-secondary`。悬停边框稍微变亮。不支持嵌套——`.card` 里面不要再放 `.card`。

---

## Editorial

### `.editorial-reading`

文章正文。见 [TYPOGRAPHY.md](./TYPOGRAPHY.md#editorial-reading)。

### `.editorial-surface`

带微弱珊瑚色（5%）调的暖灰面板。

```html
<div class="editorial-surface p-6 rounded-lg">
  <p>Subtle editorial panel — mostly neutral, barely coral.</p>
</div>
```

### `.editorial-action` / `.editorial-action-strong`

箭头链接按钮。

```html
<a href="#" class="editorial-action">Read more</a>
<a href="#" class="editorial-action-strong">Contact me →</a>
```

`:hover` 时 `gap` 从 0.35rem 扩大到 0.5rem——右侧图标或箭头会滑动，没有额外的动画。

### `.editorial-input`

```html
<input type="text" class="editorial-input" placeholder="Your name">
```

`min-height: 2.75rem`，`rounded-lg`，温色背景（`neutral-50` 掺 12% 白）。`focus` 时显示珊瑚色内发光边框。

### `.editorial-meta` / `.editorial-divider`

```html
<span class="editorial-meta">2026.05.02</span>
<hr class="editorial-divider">
```

---

## Buttons

### `.btn-primary`

```html
<button class="btn-primary">Submit</button>
```

实心按钮。亮色：`neutral-900` 背景 + 白色文字。暗色：反转（白色背景、深色文字）。`hover` 时 `opacity: 0.85`。

### `.btn-secondary`

```html
<button class="btn-secondary">Cancel</button>
```

边框按钮。亮色：透明背景 + `neutral-300` 边框。`hover` 时边框加深。暗色：白色半透明边框，文字颜色降低对比。

### `.btn-golden`

```html
<a href="#" class="btn-golden">Get started →</a>
```

Anthropic 风格的实用按钮。`index.css` 中它定义在 `@layer utilities` 而非 components——它比 `.btn-primary` 外观更紧凑（padding 更小，height 更低），但行为完全一致。

---

## Navigation

### `.glass-nav`

```html
<nav class="glass-nav sticky top-0">
  <!-- navigation content -->
</nav>
```

玻璃拟态导航栏。亮色：`rgba(250,249,245,0.88)` + `backdrop-filter: blur(8px)`。暗色：`rgba(15,17,21,0.85)`。底部有一条半透明边框分隔。

---

## Misc

### `.badge`

```html
<span class="badge">Typography</span>
```

胶囊标签。`neutral-100` 背景，`neutral-600` 文字，`rounded-full`。不占用强调色——它只是个标签，不是 CTA。

### `.divider`

```html
<div class="divider"></div>
```

1px 纯色分割线。亮色用 `neutral-200`，暗色用 `rgba(255,255,255,0.06)`。

### `.input-field`

```html
<input type="email" class="input-field" placeholder="you@example.com">
```

标准输入框。与 `.editorial-input` 的区别是它使用纯白背景和 `neutral-300` 边框，适用于需要更强视觉边界的表单场景。

---

## Admin Components

后台组件使用 `admin-*` 前缀，视觉上独立于公共站点。

### `.admin-primary-button`, `.admin-secondary-button`, `.admin-ghost-button`

```html
<button class="admin-primary-button">Save</button>
<button class="admin-secondary-button">Preview</button>
<button class="admin-ghost-button">Discard</button>
```

所有 admin 按钮 `min-height: 2.75rem`、`rounded-xl`。primary 按钮 `hover` 时 `translateY(-1px)` 微抬升。

### `.admin-table`

```html
<table class="admin-table">
  <thead>...</thead>
  <tbody>...</tbody>
</table>
```

表头 0.72rem、大写、字母间距 0.08em。每行 `hover` 时带 warm tint 背景。底部边框不透明 76%。

### `.admin-surface`

后台面板容器。`rounded-2xl`、`backdrop-filter: blur(14px)`，比 `.surface-panel` 更重。

### `.admin-filter-chip`

```html
<button class="admin-filter-chip">All posts</button>
<button class="admin-filter-chip admin-filter-chip-active">Published</button>
```

胶囊形筛选按钮。激活态用珊瑚色边框 + 淡色底。

### `.admin-status-badge`

```html
<span class="admin-status-badge admin-status-badge-success">Active</span>
<span class="admin-status-badge admin-status-badge-warning">Pending</span>
<span class="admin-status-badge admin-status-badge-danger">Failed</span>
<span class="admin-status-badge admin-status-badge-neutral">Draft</span>
```

四种语义变体。暗色模式反转背景/文字色（深色底 + 浅色文字）。

---

## Loading States

```html
<div class="skeleton h-4 w-48 rounded" /> <!-- placeholder, animate-pulse -->
<div class="border-t-2 border-brand-500 rounded-full w-6 h-6 animate-spin" /> <!-- spinner -->
```

没有独立的 skeleton 组件类——Tailwind 的 `animate-pulse` + `rounded` 就够了。
