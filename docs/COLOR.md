# Color

三套色板 + 几组语义色。所有色值均可通过 CSS 变量覆盖（详见 [CUSTOMIZATION.md](./CUSTOMIZATION.md)）。

---

## Brand — Coral

主强调色。只出现在焦点框、链接悬停、选中高亮、`text-gradient` 工具类的渐变中。不作为大面积色块使用。

| Variable | Value | Swatch | Usage |
|----------|-------|--------|-------|
| `--editorial-brand-50` | `#fef5f0` | <span style="display:inline-block;width:20px;height:20px;background:#fef5f0;border-radius:3px;vertical-align:middle;border:1px solid rgba(0,0,0,0.06)"></span> | 最浅色 — 中等面微暖调 |
| `--editorial-brand-100` | `#fde8dd` | <span style="display:inline-block;width:20px;height:20px;background:#fde8dd;border-radius:3px;vertical-align:middle;border:1px solid rgba(0,0,0,0.06)"></span> | 按钮悬停背景 |
| `--editorial-brand-200` | `#f8cbb4` | <span style="display:inline-block;width:20px;height:20px;background:#f8cbb4;border-radius:3px;vertical-align:middle;border:1px solid rgba(0,0,0,0.06)"></span> | 选中态边框 |
| `--editorial-brand-300` | `#f0b8a0` | <span style="display:inline-block;width:20px;height:20px;background:#f0b8a0;border-radius:3px;vertical-align:middle;border:1px solid rgba(0,0,0,0.06)"></span> | 暗色链接文字 |
| `--editorial-brand-400` | `#e09478` | <span style="display:inline-block;width:20px;height:20px;background:#e09478;border-radius:3px;vertical-align:middle;border:1px solid rgba(0,0,0,0.06)"></span> | 输入框焦点边框 |
| `--editorial-brand-500` | `#d97757` | <span style="display:inline-block;width:20px;height:20px;background:#d97757;border-radius:3px;vertical-align:middle"></span> | **主强调色** — 焦点环、链接悬停、交互元素 |
| `--editorial-brand-600` | `#c4624a` | <span style="display:inline-block;width:20px;height:20px;background:#c4624a;border-radius:3px;vertical-align:middle"></span> | 交互悬停态 |
| `--editorial-brand-700` | `#a8503b` | <span style="display:inline-block;width:20px;height:20px;background:#a8503b;border-radius:3px;vertical-align:middle"></span> | editorial-action-strong · text-gradient 深色端 |
| `--editorial-brand-800` | `#8a3e2e` | <span style="display:inline-block;width:20px;height:20px;background:#8a3e2e;border-radius:3px;vertical-align:middle"></span> | — |
| `--editorial-brand-900` | `#6b2f22` | <span style="display:inline-block;width:20px;height:20px;background:#6b2f22;border-radius:3px;vertical-align:middle"></span> | 暗色强调文字 |
| `--editorial-brand-950` | `#4a1f16` | <span style="display:inline-block;width:20px;height:20px;background:#4a1f16;border-radius:3px;vertical-align:middle"></span> | — |

---

## Neutral — Warm Grey

主色板。页面背景、文字、边框、分割线全部来自这套色板。

| Variable | Value | Swatch | Usage |
|----------|-------|--------|-------|
| `--editorial-neutral-50` | `#faf9f5` | <span style="display:inline-block;width:20px;height:20px;background:#faf9f5;border-radius:3px;vertical-align:middle;border:1px solid rgba(0,0,0,0.06)"></span> | 页面背景 |
| `--editorial-neutral-100` | `#f0eee6` | <span style="display:inline-block;width:20px;height:20px;background:#f0eee6;border-radius:3px;vertical-align:middle;border:1px solid rgba(0,0,0,0.06)"></span> | 段背景 / badge 背景 |
| `--editorial-neutral-200` | `#e8e6dc` | <span style="display:inline-block;width:20px;height:20px;background:#e8e6dc;border-radius:3px;vertical-align:middle;border:1px solid rgba(0,0,0,0.06)"></span> | 卡片边框、分割线 |
| `--editorial-neutral-300` | `#c2c0b6` | <span style="display:inline-block;width:20px;height:20px;background:#c2c0b6;border-radius:3px;vertical-align:middle;border:1px solid rgba(0,0,0,0.06)"></span> | 输入框边框、次要 UI |
| `--editorial-neutral-400` | `#8a8780` | <span style="display:inline-block;width:20px;height:20px;background:#8a8780;border-radius:3px;vertical-align:middle"></span> | editorial-meta、placeholder、次要文字 |
| `--editorial-neutral-500` | `#5e5d59` | <span style="display:inline-block;width:20px;height:20px;background:#5e5d59;border-radius:3px;vertical-align:middle"></span> | 正文文字 |
| `--editorial-neutral-600` | `#3d3d3a` | <span style="display:inline-block;width:20px;height:20px;background:#3d3d3a;border-radius:3px;vertical-align:middle"></span> | 导航文字、页脚 |
| `--editorial-neutral-700` | `#30302e` | <span style="display:inline-block;width:20px;height:20px;background:#30302e;border-radius:3px;vertical-align:middle"></span> | editorial-reading 正文 |
| `--editorial-neutral-800` | `#222220` | <span style="display:inline-block;width:20px;height:20px;background:#222220;border-radius:3px;vertical-align:middle"></span> | 次标题、强文字 |
| `--editorial-neutral-900` | `#141413` | <span style="display:inline-block;width:20px;height:20px;background:#141413;border-radius:3px;vertical-align:middle"></span> | 标题、链接、主按钮 |

对比 Tailwind 默认的 slate/stone 系列——neutral-50 是 #faf9f5（暖白）不是 #f8fafc（冷白）。差 6 个色值，但整站气质不同。

---

## Gold

次要强调色，使用场景有限（徽章、等级标记等）。

| Variable | Value | Swatch |
|----------|-------|--------|
| `--editorial-gold` | `#eda100` | <span style="display:inline-block;width:20px;height:20px;background:#eda100;border-radius:3px;vertical-align:middle"></span> |
| `--editorial-gold-light` | `#f5c040` | <span style="display:inline-block;width:20px;height:20px;background:#f5c040;border-radius:3px;vertical-align:middle"></span> |
| `--editorial-gold-dark` | `#c88600` | <span style="display:inline-block;width:20px;height:20px;background:#c88600;border-radius:3px;vertical-align:middle"></span> |

---

## Semantic

用在状态徽章、提示。

| Variable | Value | Swatch |
|----------|-------|--------|
| `--editorial-success` | `#5F6F52` | <span style="display:inline-block;width:20px;height:20px;background:#5F6F52;border-radius:3px;vertical-align:middle"></span> |
| `--editorial-warning` | `#C4A77D` | <span style="display:inline-block;width:20px;height:20px;background:#C4A77D;border-radius:3px;vertical-align:middle"></span> |
| `--editorial-danger` | `#B85C38` | <span style="display:inline-block;width:20px;height:20px;background:#B85C38;border-radius:3px;vertical-align:middle"></span> |
| `--editorial-info` | `#7C8B9A` | <span style="display:inline-block;width:20px;height:20px;background:#7C8B9A;border-radius:3px;vertical-align:middle"></span> |

---

## Dark Mode Surface

暗色模式不是亮色模式的"反色"。它是一套独立的暖棕色调色盘，文字对比度略低于亮色模式——全白文本在深色背景上会让眼睛累。

| Variable | Value | Swatch | Usage |
|----------|-------|--------|-------|
| `--editorial-bg-primary` | `#1A1714` | <span style="display:inline-block;width:20px;height:20px;background:#1A1714;border-radius:3px;vertical-align:middle;border:1px solid rgba(255,255,255,0.08)"></span> | 页面背景 |
| `--editorial-bg-secondary` | `#242019` | <span style="display:inline-block;width:20px;height:20px;background:#242019;border-radius:3px;vertical-align:middle;border:1px solid rgba(255,255,255,0.08)"></span> | 卡片 / 层背景 |
| `--editorial-bg-tertiary` | `#2E2820` | <span style="display:inline-block;width:20px;height:20px;background:#2E2820;border-radius:3px;vertical-align:middle;border:1px solid rgba(255,255,255,0.08)"></span> | 输入框、badge 背景 |
| `--editorial-bg-elevated` | `#383026` | <span style="display:inline-block;width:20px;height:20px;background:#383026;border-radius:3px;vertical-align:middle;border:1px solid rgba(255,255,255,0.08)"></span> | 下拉菜单、弹窗 |
| `--editorial-text-primary` | `#F5F1E8` | <span style="display:inline-block;width:20px;height:20px;background:#F5F1E8;border-radius:3px;vertical-align:middle;border:1px solid rgba(0,0,0,0.06)"></span> | 标题 |
| `--editorial-text-secondary` | `#A89B85` | <span style="display:inline-block;width:20px;height:20px;background:#A89B85;border-radius:3px;vertical-align:middle;border:1px solid rgba(0,0,0,0.06)"></span> | 正文 |
| `--editorial-text-tertiary` | `#6B5D4D` | <span style="display:inline-block;width:20px;height:20px;background:#6B5D4D;border-radius:3px;vertical-align:middle;border:1px solid rgba(0,0,0,0.06)"></span> | 元信息、placeholder |

---

## Functional

| Variable | Value | Usage |
|----------|-------|-------|
| `--editorial-link` | `#141413` | 链接文字（亮色） |
| `--editorial-link-hover` | `#d97757` | 链接悬停 |
| `--editorial-interactive` | `#d97757` | 交互元素 |
| `--editorial-focus-ring` | `#d97757` | `:focus-visible` 外轮廓 |
| `--editorial-selection-bg` | `rgba(204, 120, 92, 0.5)` | `::selection` 背景，半透明以免遮住文字 |

---

## Surface Border & Background

| Variable | Value | Usage |
|----------|-------|-------|
| `--editorial-surface-border-weak` | `rgba(194, 192, 182, 0.25)` | 默认边框 |
| `--editorial-surface-border-strong` | `rgba(194, 192, 182, 0.45)` | 悬停高亮边框 |
| `--editorial-surface-soft` | `rgba(240, 238, 230, 0.76)` | `.surface-panel` 背景（亮色） |
| `--editorial-surface-soft-dark` | `rgba(255, 255, 255, 0.035)` | `.surface-panel` 背景（暗色） |
