# Motion

一条缓动曲线贯穿所有动画。两条分层策略处理性能。

---

## Easing Curve

```css
cubic-bezier(0.16, 1, 0.3, 1)
```

这是一个"先快后慢"的曲线：

- 开头 16% 快速响应——操作有即时反馈
- 中间 70% 缓出——不拖沓但也不突兀
- 结尾在 1.0 处"触底"——没有弹性回弹

Tailwind 中通过 `--ease-out` 变量映射，Usage：

```html
<div class="transition-all duration-300 ease-out">
```

等同于：

```css
transition: all 300ms cubic-bezier(0.16, 1, 0.3, 1);
```

第二条曲线 `ease-in-out`（`cubic-bezier(0.4, 0, 0.2, 1)`）用于主题切换等对称进出场景。

---

## Animation Types

只有四种动画模式：

| 类型 | 参数 | 使用场景 |
|------|------|---------|
| Fade up | `opacity: 0 → 1`, `y: 20 → 0` | Hero 文字、section 标题 |
| Stagger | `delay: index * 0.05-0.1s` | 卡片列表、博客文章列表 |
| Hover scale | `scale: 1.05` | 卡片图片 |
| Gap expand | `gap: 0.35rem → 0.5rem` | editorial-action 箭头滑动 |

没有：视差滚动、3D 翻转、打字机效果、鼠标跟随。一个页面只选一种动画模式。

---

## Motion Policy

`useMotionPolicy()` 是全局动画策略控制器，运行时检测设备和用户偏好：

| 属性 | 判断逻辑 |
|------|---------|
| `reducedMotion` | `window.matchMedia('(prefers-reduced-motion: reduce)')` |
| `deviceTier` | `low` (<768px or <=4GB or <=4 cores or saveData) / `medium` / `high` (>=1280px and >=8GB and >=8 cores) |
| `allowAmbient` | `!reducedMotion && deviceTier !== 'low'` |
| `allowDepth` | `!reducedMotion && deviceTier === 'high'` |
| `revealDuration` | `0.01s` (reduced) / `0.7s` (normal) |

只有当你打开了系统"减少动效"或使用低端设备时，所有动画才会被一次性压缩到不可感知的程度——而不是靠每个组件单独判断。

```js
const { reducedMotion, allowAmbient, revealDuration } = useMotionPolicy()

if (!reducedMotion) {
  // 播放入场动画
}
```

---

## Reduced Motion

一旦 `prefers-reduced-motion: reduce` 被激活：

- 所有 `motion.div` 的 `duration` 变为 `0.01s`
- `stagger` delay 变为 `0`
- Ambient 光斑、纹理叠加等装饰性动效被移除
- 交互式 hover 动效被移除（不影响功能性的 hover 态颜色变化）

没有任何动画是不可跳过的。这不是可访问性 checklist 上的勾选框——它是设计约束。

---

## Hover Effects

`.card-image-hover` 的图片缩放使用 `transition: transform 0.6s cubic-bezier(0.16, 1, 0.3, 1)`，hover 时 `scale(1.05)`。

`.editorial-action` 的 `gap` 从 `0.35rem` 扩展到 `0.5rem`——单纯靠 spacing 变化产生动感，不需要 `translateX`。

后台 admin 按钮 `translateY(-1px)` 微抬升，同样使用同一缓出曲线。

---

## Dark Mode Transition

```css
body {
  transition: background-color 0.3s ease, color 0.3s ease;
}
```

亮/暗切换时，背景色和文字色用 300ms 淡入淡出。不是瞬间闪变——也不是漫长的 1s 渐变。300ms 是"刚好能感知到变化但不会不耐烦"的阈值。
