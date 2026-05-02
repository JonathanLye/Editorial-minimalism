# Design Philosophy

大多数个人网站太吵了。

不是动画太多——动画可以做得很好。问题是太多网站同时开了太多"频道"：渐变背景 + 视差滚动 + 打字机效果 + 鼠标跟随光晕。它们互相打架，最后你什么都记不住。

Editorial Minimalism 的出发点是：每个页面只允许一个视觉主角。

## Tenets

### 1. Content first, effects second

Hero 区在特效播放之前就回答三个问题：你是谁、你做什么、下一步去哪。动效是增强，不是入口。

### 2. One motif per page

这一页如果有交互式技能树，就别再塞粒子背景。如果有长篇博客，就别在滚动时触发视差。强者的个人网站从不堆砌技巧——它们挑选一个想法，做到位。

### 3. Warm restraint

调色盘从纸媒借，不从 Dribbble 借。暖灰而不是冷灰（#faf9f5 不是 #f8fafc）。暗色模式是暖皮棕色，不是午夜蓝。珊瑚色（#d97757）出现了，但只出现在焦点框、链接下划线、选中高亮——它不抢戏。

### 4. Surface over shadow

不用沉重的投影。用半透明表面 + 模糊 + 微弱纹理代替。`.surface-panel` 的 `backdrop-filter: blur(2px)` 比 `box-shadow` 更适合"轻量抬升"这个语义。

### 5. Motion as choreography, not decoration

缓动曲线只有一条：`cubic-bezier(0.16, 1, 0.3, 1)`。动画类型只有几种：渐入、滚动显现、悬停微动。没有来回弹跳、没有随机粒子。`prefers-reduced-motion` 必须让所有动效能被一次性关掉。

### 6. Typography is identity

中文正文用霞鹜文楷（一套手写风格的开源楷体），英文标题用 Source Serif 4。这个组合决定了整个站点的气质：不是科技公司，是一个写字的人。

### 7. Progressive enhancement, not progressive degradation

`.btn-golden` 的 `transition` 只有 200ms。选中高亮用了 `rgba(204, 120, 92, 0.5)`——半透明意味着即使你不小心把 `::selection` 用在图片上，也不至于完全遮住内容。

这不是后来修的——这是设计时就定好的。

### 8. Admin ≠ public

管理后台用 `admin-*` 类，有独立的表面层次和按钮系统。`.admin-table` 的表头字号 0.72rem、间距 0.08em、大写——和 `.editorial-reading` 完全不是一个节奏。这不是疏忽，是故意的。

### 9. Dark mode is a separate palette

暗色模式不是反相或降低亮度。它是重新选色：

| 角色 | 亮色 | 暗色 |
|------|------|------|
| 背景 | #faf9f5 暖米白 | #1A1714 暖皮棕 |
| 正文 | #5e5d59 暖灰 | #A89B85 暖米色 |
| 标题 | #141413 深棕黑 | #F5F1E8 奶油白 |
| 边框 | rgba(194,192,182,0.25) | rgba(255,255,255,0.08) |

暗色模式的文字对比度不是最高的——它故意降低了 10-15%，因为深色背景下全白文本让眼睛疲劳。

### 10. Surface 的 `color-mix()` 技巧

整个系统中多处使用 CSS `color-mix()` 函数：

```css
background: color-mix(in srgb, var(--editorial-neutral-50) 82%, var(--editorial-brand-500) 5%);
```

这比定义一个新的色值更诚实——它明确表达了"这是 5% 的珊瑚混在背景里"，而不是"这是一个我花半小时调出来的新颜色"。

---

## 参考

这套系统受以下站点影响：

- [Bruno Simon](https://bruno-simon.com/)
- [Riley Lucas](https://rileylucas.com/)
- [Tobias van Schneider](https://vanschneider.com/)
- [Dustin Curtis](https://dustincurtis.com/)

但它们不是答案。答案在 `src/styles/index.css` 的第 14 行到第 174 行——那里定义了一个调色盘。
