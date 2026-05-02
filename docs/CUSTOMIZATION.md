# Customization

所有设计变量通过 CSS 自定义属性暴露。改几个值就能变成你自己的设计系统。

---

## Change Brand Color

```css
:root {
  --editorial-brand-500: #6366f1;  /* 把珊瑚换成 indigo */
  --editorial-brand-50: #eef2ff;
  --editorial-brand-100: #e0e7ff;
  --editorial-brand-200: #c7d2fe;
  --editorial-brand-300: #a5b4fc;
  --editorial-brand-400: #818cf8;
  --editorial-brand-600: #4f46e5;
  --editorial-brand-700: #4338ca;
  --editorial-brand-800: #3730a3;
  --editorial-brand-900: #312e81;
  --editorial-brand-950: #1e1b4b;
}
```

品牌色覆盖后，以下元素自动跟随：

- `:focus-visible` 外轮廓
- 链接悬停色
- `::selection` 背景
- `.editorial-action-strong` 颜色
- `text-gradient` 渐变色
- `.editorial-reading blockquote` 左边线
- `.admin-filter-chip-active` 边框

不需要改名。`--editorial-brand-500` 被赋新值，所有引用 `var()` 的地方自动更新。

---

## Change Neutral Palette

```css
:root {
  --editorial-neutral-50: #f8fafc;   /* Tailwind slate-50 */
  --editorial-neutral-100: #f1f5f9;
  --editorial-neutral-200: #e2e8f0;
  --editorial-neutral-300: #cbd5e1;
  --editorial-neutral-400: #94a3b8;
  --editorial-neutral-500: #64748b;
  --editorial-neutral-600: #475569;
  --editorial-neutral-700: #334155;
  --editorial-neutral-800: #1e293b;
  --editorial-neutral-900: #0f172a;
}
```

把暖灰改成冷灰。如果你要做科技公司风格的站点，这是最快的路径。

---

## Change Fonts

```css
:root {
  --editorial-font-display: 'Inter', sans-serif;
  --editorial-font-body-zh: 'Noto Sans SC', sans-serif;
  --editorial-font-sans: 'Inter', sans-serif;
  --editorial-font-mono: 'JetBrains Mono', monospace;
}
```

把 serif 标题改成 Inter + Noto Sans，站点气质从"编辑"变成"产品"。

---

## Change Dark Mode Colors

```css
:root {
  --editorial-bg-primary: #0f1115;       /* cool dark */
  --editorial-bg-secondary: #161922;
  --editorial-bg-tertiary: #1d2029;
  --editorial-bg-elevated: #252836;
  --editorial-text-primary: #ededee;
  --editorial-text-secondary: #b0b3b8;
  --editorial-text-tertiary: #72757e;
}
```

暖棕暗色 → 深蓝暗色（类似 Linear / Vercel 风格）。注意 `--color-link` 和 `--color-link-hover` 在 `.dark` 选择器中仍有单独值，需要额外覆盖：

```css
.dark {
  --editorial-link: var(--editorial-brand-300);
  --editorial-link-hover: var(--editorial-brand-200);
}
```

---

## Add Spacing

```css
@theme {
  --spacing-32: 8rem;
  --spacing-40: 10rem;
}
```

本系统只定义到 `24`（6rem）。如果你需要更大的间距，在项目层的 `@theme` 中扩展即可——Tailwind v4 的多层 @theme 会合并。

---

## Remove Admin Layer

如果你不需要 admin 后端的 `admin-*` 组件类，最简单的方式是只引入 `tokens.css`：

```css
/* 而不是 index.css */
@import "editorial-minimalism/tokens.css";
```

然后自己写 `@layer` 规则。或者用 PostCSS 的 `postcss-import` 配合 `@import` filter 选择性加载。

---

## Full Variable Reference

完整的 `--editorial-*` 变量清单见 [tokens.css](../tokens.css)。每个变量都有对应 Tailwind Utility Class（通过 `index.css` 的 `@theme` 映射）——覆盖 CSS 变量即可同时更新 Utility Class。

| 变量前缀 | 控制内容 | Tailwind 示例 |
|----------|---------|---------------|
| `--editorial-brand-*` | 品牌色 | `bg-brand-500`, `text-brand-500` |
| `--editorial-neutral-*` | 中性色 | `bg-neutral-50`, `text-neutral-900` |
| `--editorial-font-*` | 字族 | `font-display`, `font-mono` |
| `--editorial-text-*` | 字号 | `text-xs`, `text-4xl` |
| `--editorial-radius-*` | 圆角 | `rounded-lg`, `rounded-xl` |
| `--editorial-shadow-*` | 阴影 | `shadow-sm`, `shadow-md` |
| `--editorial-duration-*` | 过渡时长 | `duration-200` |
| `--editorial-ease-*` | 缓动曲线 | `ease-out` |
