# 色彩、表面层级与材质系统（Color & Surface）

## 1. 感知色彩模型：告别 HSL 的视觉骗局

传统 RGB / HSB / HSL 并非感知均匀色彩空间——HSL 中 `L = 50%` 的纯黄与纯蓝，在人眼中的主观亮度差异极大，直接基于 HSL 推导深浅主题极易失控。

### Google HCT 与 Web 端 OKLCH 等价实践

- **Google HCT（Hue, Chroma, Tone）**：把 CAM16 的色相/色度模型与 CIE-Lab 的感知明度（`L*`）结合。
  - **对比度数学保底公式**：
    - `ΔTone ≥ 40` → 数学上必然保证对比度 **`≥ 3.0:1`**（满足大标题、UI 图形与图标无障碍标准）。
    - `ΔTone ≥ 50` → 数学上必然保证对比度 **`≥ 4.5:1`**（满足 WCAG AA 正文可读性标准）。
- **Web CSS 实战等价方案 — `oklch(L C H)`**：
  - 现代浏览器原生支持 `oklch()`，`L`（0–100% 或 0–1）直接对应人眼感知亮度，`C` 控制彩度，`H` 控制色相。
  - 实战规则：保持 `H` 不变，通过固定 `L` 差值派生明暗阶梯（例如正文与背景 `|L_fg - L_bg| ≥ 0.45` 稳妥达标）；高饱和背景配白字时若发飘，小幅下调背景 `C` 或降低 `L`。
  - 配合 `color-mix(in oklch, var(--accent) 12%, var(--surface))` 生成带品牌微偏的容器底色，避免生硬死灰。

---

## 2. Google Material 3 五级 Surface Container 层级

用“微差表面色阶”取代浓重黑阴影和满屏边框。浅色模式下随层级升高颜色**微暗**；深色模式下随层级升高颜色**微亮**（模拟越靠近光源/用户越亮）：

| 容器角色 Token | 浅色 Tone (0–100) | 深色 Tone (0–100) | 典型工程用途 |
|---|---:|---:|---|
| `surfaceContainerLowest` | 100 | 4 | 最弱强调背景、全页基础底布 |
| `surfaceContainerLow` | 96 | 10 | 次级分组卡片、侧栏列表、输入区 |
| `surfaceContainer` | 94 | 12 | 默认功能面板、导航容器、常规卡片 |
| `surfaceContainerHigh` | 92 | 17 | 浮动卡片、搜索框、轻量对话框 |
| `surfaceContainerHighest` | 90 | 22 | 顶层弹窗、Tooltips、模态遮罩 |

**执行原则**：相邻层级尽量跨 1–2 级使用（如底布 `Lowest` 上放 `Low` 或 `Container` 卡片），无需额外画 `1px` 实线边框即可一眼辨清主次。

---

## 3. State Layers：用数学公式统一所有交互态

禁止为 Hover / Focus / Pressed 单独挑选十六进制色值。统一在容器底色之上叠加**前景色（Content / On-Surface 色）的半透明遮罩**：

| 交互状态 | 叠加不透明度 | CSS 实现思路 |
|---|---:|---|
| **Hover** | **`8%`** (`0.08`) | `color-mix(in srgb, currentColor 8%, transparent)` |
| **Focus** | **`10%`** (`0.10`) | `color-mix(in srgb, currentColor 10%, transparent)`（另配独立 Focus Ring） |
| **Pressed** | **`10%`** (`0.10`) | `color-mix(in srgb, currentColor 10%, transparent)` |
| **Dragged** | **`16%`** (`0.16`) | `color-mix(in srgb, currentColor 16%, transparent)` |

---

## 4. Linear / Vercel / Stripe 中性色与细线纪律

1. **Tinted Neutrals（带色偏中性灰）**：
   - 严禁纯黑 `#000000` 配纯白 `#FFFFFF` 和纯灰 `#808080`。
   - 深色专业工具底布注入极微弱冷色偏（如 `#08090A`、`#0B0D12`、`#111318`），卡片抬升到 `#151820`~`#1A1D24`；浅色画布用微暖或微冷纸感白（如 `#FAF9F7`、`#F8FAFC`）。
2. **1px Hairline Border（月光细线）**：
   - 深色模式用半透明白线勾勒结构：`1px solid rgba(255, 255, 255, 0.07)`（悬停可提至 `0.14`）。
   - 浅色模式用低透明度深灰线：`1px solid rgba(15, 23, 42, 0.08)`。
   - 仅在卡片与背景明度差较小时作为辅助边界，不可叠出网格铁丝网感。
3. **Monochrome + 1 Accent**：
   - 界面 90% 面积由中性色阶统治；仅保留 **1 个主强调色** 指向主要 CTA、激活态或核心数据。多色标签（Tag/Badge）须用极低饱和度浅底（如 `10%–14%` 透明底 + 高可读深/亮文字）。

---

## 5. Apple Liquid Glass 物理材质配方与三层分工

在纯死黑（`#000000`）上直接加 `backdrop-filter: blur()` 只会得到发灰发脏的半透明塑料。真正的苹果液态玻璃质感必须同时具备 **底层环境光场 + 三层玻璃分工 + 镜面倒角高光 + 可读性兜底**：

### 5.1 底层固定环境光场（让玻璃有光可折射）

没有背景光影，玻璃就无法产生折射层次。全屏应用或暗黑仪表盘底层必须放一层固定柔焦光场：

```css
.ambient-light-field {
  position: fixed;
  inset: 0;
  z-index: -1;
  pointer-events: none;
  background:
    radial-gradient(65% 45% at 18% 12%, rgba(232, 108, 62, 0.16), transparent 65%),
    radial-gradient(55% 45% at 86% 42%, rgba(72, 149, 239, 0.14), transparent 68%),
    radial-gradient(60% 45% at 35% 88%, rgba(94, 180, 170, 0.10), transparent 70%),
    #05070C;
}
```

### 5.2 三层玻璃分工（严禁嵌套双层 `backdrop-filter`）

| 玻璃层级 | 适用组件 | 物理参数与视觉护栏 |
|---|---|---|
| **Tier 1 · 高透液态玻璃** | 顶部悬浮按钮、浮动导航胶囊、工具条（Chrome） | `background: rgba(255,255,255,0.10)`、`backdrop-filter: blur(24px) saturate(190%)`、顶部强镜面高光 `inset 0 1px 0.5px rgba(255,255,255,0.35)`；圆形按钮视觉尺寸压轻至 `38–40px`（保持 `44px` 隐形热区） |
| **Tier 2 · 深烟熏磨砂玻璃** | 暗色仪表盘主内容 Bento 卡片（**需配合 5.1 环境光场与高对比亮字**） | `linear-gradient(160deg, rgba(255,255,255,0.085) 0%, rgba(18,22,32,0.58) 100%)`、`backdrop-filter: blur(26px) saturate(175%)` + `1px` 左上亮→右下暗 **Specular 倒角边框** + 顶部高光 `inset 0 1px 0 rgba(255,255,255,0.22)` |
| **Tier 3 · 轻量内嵌凹槽** | 卡片内 2×2 子格、分段控件、列表内嵌卡 | **禁止再开 `backdrop-filter`**（防手机掉帧与文字发糊），改用 `background: rgba(255,255,255,0.045)` + `inset 0 1px 0 rgba(255,255,255,0.08)`，圆角严格遵守 `R_inner = R_outer - padding` |

### 5.3 可直接复制的暗色液态玻璃 CSS 类

```css
/* Tier 1: 高透悬浮 Chrome 按钮/胶囊 */
.glass-chrome {
  background: rgba(255, 255, 255, 0.10);
  backdrop-filter: blur(24px) saturate(190%);
  -webkit-backdrop-filter: blur(24px) saturate(190%);
  border: 1px solid rgba(255, 255, 255, 0.22);
  box-shadow:
    inset 0 1px 0.5px rgba(255, 255, 255, 0.35),
    0 8px 24px rgba(0, 0, 0, 0.35);
}

/* Tier 2: 深烟熏磨砂主卡片 */
.glass-card-smoked {
  position: relative;
  background: linear-gradient(160deg, rgba(255, 255, 255, 0.085) 0%, rgba(18, 22, 32, 0.58) 100%);
  backdrop-filter: blur(26px) saturate(175%);
  -webkit-backdrop-filter: blur(26px) saturate(175%);
  border: 1px solid rgba(255, 255, 255, 0.12);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.22);
}

/* Tier 3: 卡片内嵌子格（零 blur 开销） */
.glass-recessed {
  background: rgba(255, 255, 255, 0.045);
  box-shadow: inset 0 1px 0 rgba(255, 255, 255, 0.08);
}

/* 可读性护栏：高对比偏好或无透明支持时回退实色 */
@media (prefers-contrast: more) {
  .glass-chrome, .glass-card-smoked {
    backdrop-filter: none;
    background: #141822;
    border-color: rgba(255, 255, 255, 0.28);
  }
}
```

> **传统高密度长文/表格护栏**：纯文档阅读页或密集财务表格仍禁止大面积半透明背景，应使用高不透明度（浅色 `≥ 0.78`、深色 `≥ 0.72`）或 Section 2 的实色 `Surface Container`；暗色玻璃上的主字保持 `#F4F6FA`，次级文字不低于 `rgba(235, 240, 248, 0.62)`。

---

## 6. 可直接复制的 CSS 双主题 Token 骨架

```css
:root {
  --ref-hue: 255;
  --ref-accent: oklch(0.56 0.21 var(--ref-hue));

  /* Light Surface Ramp (Tone 100 -> 90) */
  --sys-surface-lowest: oklch(0.99 0.004 var(--ref-hue));
  --sys-surface-low: oklch(0.96 0.006 var(--ref-hue));
  --sys-surface: oklch(0.94 0.008 var(--ref-hue));
  --sys-surface-high: oklch(0.92 0.010 var(--ref-hue));
  --sys-surface-highest: oklch(0.90 0.012 var(--ref-hue));

  /* Ink & Hairline */
  --sys-text-primary: oklch(0.18 0.015 var(--ref-hue));
  --sys-text-secondary: oklch(0.45 0.012 var(--ref-hue));
  --sys-text-muted: oklch(0.58 0.010 var(--ref-hue));
  --sys-border-hairline: rgba(15, 23, 42, 0.08);
  --sys-accent: var(--ref-accent);

  /* Glass Chrome */
  --sys-glass-bg: rgba(255, 255, 255, 0.78);
  --sys-glass-border: rgba(255, 255, 255, 0.65);
}

[data-theme="dark"] {
  --ref-accent: oklch(0.68 0.19 var(--ref-hue));

  /* Dark Surface Ramp (Tone 4 -> 22) */
  --sys-surface-lowest: oklch(0.13 0.010 var(--ref-hue));
  --sys-surface-low: oklch(0.17 0.012 var(--ref-hue));
  --sys-surface: oklch(0.20 0.014 var(--ref-hue));
  --sys-surface-high: oklch(0.24 0.016 var(--ref-hue));
  --sys-surface-highest: oklch(0.28 0.018 var(--ref-hue));

  /* Anti-Halation Ink & Hairline */
  --sys-text-primary: oklch(0.93 0.006 var(--ref-hue));
  --sys-text-secondary: oklch(0.74 0.010 var(--ref-hue));
  --sys-text-muted: oklch(0.56 0.010 var(--ref-hue));
  --sys-border-hairline: rgba(255, 255, 255, 0.08);
  --sys-accent: var(--ref-accent);

  --sys-glass-bg: rgba(18, 20, 26, 0.74);
  --sys-glass-border: rgba(255, 255, 255, 0.14);
}
```
