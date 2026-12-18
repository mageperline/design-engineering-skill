# 排版、字体工程与光学对齐（Typography & Optics）

## 1. 可变字体（Variable Fonts）工程实践

Google（**Google Sans Flex** 六轴：`wght`, `wdth`, `slnt`, `ROND`, `opsz`, `GRAD`）、Apple（**SF Pro**）与 Linear/Vercel（**Inter Variable** / **Geist Sans**）都将可变字体当作界面工程部件，而非单纯换皮肤。

### 1.1 消除导航/Tab 悬停抖动（Zero-Reflow Weight Shift）

直接把悬停或激活项的 `font-weight` 从 `400` 改为 `600` 会改变字符水平宽度，导致整行导航跳动。

- **方案 A（字体支持 `GRAD` 轴，如 Google Sans Flex / Roboto Flex）**：保持 `font-weight` 不变，悬停或选中时仅上调 `GRAD` 轴（增加墨量而不改占位宽）：
  ```css
  .nav-item {
    font-variation-settings: "GRAD" 0;
    transition: font-variation-settings 150ms ease;
  }
  .nav-item:hover,
  .nav-item[aria-current="page"] {
    font-variation-settings: "GRAD" 50;
  }
  ```
- **方案 B（通用字体兜底，如 Inter / 中文黑体）**：利用伪元素按加粗后文本预先撑开固定宽度，彻底锁死盒模型：
  ```css
  .nav-item {
    display: inline-flex;
    flex-direction: column;
    align-items: center;
  }
  .nav-item::after {
    content: attr(data-text);
    font-weight: 600;
    height: 0;
    visibility: hidden;
    overflow: hidden;
    pointer-events: none;
  }
  ```

### 1.2 深色模式抗光晕（Halation Compensation）

黑底白字因人眼光晕效应会显得比同字重的白底黑字更粗、发虚。

- **有 `GRAD` 轴**：深色模式下设 `"GRAD" -25` 至 `-50`，微微削细笔画实现明暗**光学等重（Optical Parity）**。
- **无 `GRAD` 轴（Web / 跨端通用）**：
  1. 正文色不用 `#FFFFFF`，改用柔和亮灰（`#EDEDED` ~ `#F2F3F5`）。
  2. 启用抗锯齿微调：`-webkit-font-smoothing: antialiased; -moz-osx-font-smoothing: grayscale;`。
  3. 若使用可变字体，可效仿 Linear 设定精细中间字重（如亮色 `450`/`510`，暗色微降至 `400`/`480`）。

### 1.3 光学尺寸（`opsz`）、负字距与等宽数字

- **开启光学字号适配**：全局设置 `font-optical-sizing: auto;`，让大标题自动收敛细节与字距，小字号自动撑开字怀（Counter）。
- **大标题负字距（Display Tight Tracking）**：字号 `≥ 32px` 时设置 `letter-spacing: -0.02em` ~ `-0.035em`、`line-height: 1.05` ~ `1.2`，消除字母间的散漫感。
- **正文阅读舒适区**：
  - 中文正文：`line-height: 1.65` ~ `1.75`，单行字数控制在 `30–42` 个汉字；
  - 英文正文：`line-height: 1.5` ~ `1.6`，`max-width: 65ch`。
- **数据与状态数字强制等宽**：所有 KPI 卡片、表格、倒计时、版本号、页码必须开启：
  ```css
  font-variant-numeric: tabular-nums;
  ```
  防止数值刷新或跨行对齐时左右跳动。

---

## 2. 字图同骨与全球化排版基建

1. **图标与文字笔画同源**：
   - 使用 **Material Symbols** 时，同步调节 `wght`、`opsz`、`GRAD` 与正文对齐；激活状态切换优先将 `FILL` 从 `0` 平滑过渡到 `1`（避免线框与填充两套图标硬切）。
   - 使用静态图标库（如 Lucide / SF Symbols）时，确保 `14–16px` 正文旁图标线宽保持在 `1.5px`~`1.75px`，避免图标过粗压过文字。
2. **中英混排字体栈（防豆腐块与跨平台一致）**：
   - 推荐栈：`"Google Sans Flex", "Inter", "PingFang SC", "Noto Sans SC", "Microsoft YaHei UI", system-ui, sans-serif`。
   - 等宽栈：`"JetBrains Mono", "Geist Mono", ui-monospace, "Cascadia Mono", Consolas, monospace`。
   - **Web 字体性能交付**：多语种或大字体（如 Noto Sans SC）严禁整包阻塞加载，必须通过 `WOFF2` + `unicode-range` 动态子集按需加载 + `font-display: swap`。

---

## 3. 光学对齐与几何补偿清单

人眼不看像素坐标，只看重心与留白质量。以下四条在组件与版式审查中必须核对：

### 3.1 同心圆角公式（Concentric Radii）

嵌套圆角若取相同圆角值，四角会显得向外鼓胀或中间捏瘪。必须严格满足 Apple HIG 同心规律：

$$R_{\text{outer}} = R_{\text{inner}} + \text{padding}$$

（反向推算：$R_{\text{inner}} = \max(4\text{px},\ R_{\text{outer}} - \text{padding})$）

- **实例**：外层卡片 `border-radius: 20px`，内边距 `padding: 8px` → 内层图片/按钮/子卡圆角必须是 **`12px`**。
- **CSS 变量写法**：
  ```css
  .card-outer {
    --radius-outer: 20px;
    --pad: 8px;
    border-radius: var(--radius-outer);
    padding: var(--pad);
  }
  .card-inner {
    border-radius: max(4px, calc(var(--radius-outer) - var(--pad)));
  }
  ```

### 3.2 带图标按钮的非对称内边距

参考 Material 3 经典带前置图标胶囊按钮（图标 `18dp`、图文间距 `8dp`、左侧 `16dp`、右侧 `24dp`）：
- **原因**：图标轮廓在正方形框内自带边缘留白；若左右机械对称，按钮左侧会视觉空虚、文字整体右偏。
- **通用规则**：带前置图标的按钮，**图标侧水平 padding 应比纯文字侧收窄 `25%–33%`**（例如常规按钮 `padding: 0 20px` 时，带左侧图标按钮改为 `padding: 0 20px 0 14px`，图文间距 `8px`）。

### 3.3 特殊几何重心补偿

- **三角形播放按钮**：正三角形在水平几何居中时视觉明显偏左，必须向右偏移约图形宽度的 **`6%–10%`**（如 `translateX(1px)`~`translateX(2px)`）。
- **圆形与弧形字符过冲（Overshoot）**：像 Google “G” 标或大字号 `O`、`C`、`S`，顶端和底端略微超出平顶字母基线才能显得一样高；自定义 SVG 图标与圆环对齐时也应遵从此视觉规律。

### 3.4 视觉尺寸与触控热区解耦

保持视觉轻盈的同时不牺牲点击容错率：
- **视觉实体**：小图标按钮或关闭按钮的可见图标可保持 `20×20px`~`24×24px`。
- **交互热区**：可点击热区必须 **`≥ 44×44px`**（Apple HIG）或 **`≥ 48×48dp`**（Google M3）。
- **纯 CSS 零占空间扩展热区**：
  ```css
  .icon-btn {
    position: relative;
    width: 28px;
    height: 28px;
  }
  .icon-btn::after {
    content: "";
    position: absolute;
    inset: -10px; /* 28 + 20 = 48px 热区，不挤压周围排版 */
  }
  ```
