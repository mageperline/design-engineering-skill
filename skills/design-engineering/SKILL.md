---
name: design-engineering
description: >-
  将 Google (Material 3 Expressive)、Apple (HIG / Liquid Glass) 与 Linear / Vercel / Stripe 的设计工程范式落地到实际工程中。适用于 Web 前端开发、页面视觉改版、Design Token 与组件库搭建、作品集与仪表盘 UI 设计、PPT/演示文稿视觉规范与母版制作（16:9 幻灯片、python-pptx、HTML Slides/Slidev、Keynote/PowerPoint 视觉指导），以及现有界面的美学与体验审计。关键词：UI设计、前端美学、高级感、设计系统、Design Engineering、Material Design、Apple风格、Liquid Glass、Linear风格、色彩色阶、光学对齐、弹簧动效、PPT设计、幻灯片排版、视觉优化。
---

# Design Engineering — 跨端视觉与设计工程规范

把 Google、Apple 与 Linear / Vercel / Stripe 经过大规模工程验证的“隐形设计细节”，转译为可直接写进代码、样式令牌与幻灯片母版的数值规范与验收门禁。

## 定位与协作边界

- **本 Skill 负责**：视觉范式定调、感知色彩与表面色阶、字体光学微操、圆角与热区补偿、物理动效与前端性能规范、通用 16:9 PPT 版式系统，以及交付前审计。
- **与已有 Skill 的分工**：
  - 学术论文转汇报 PPT：由 `nature-paper2ppt` 主导论文证据链与学术叙事，本 skill 提供色阶系统、Bento/Surface 布局与视觉自检。
  - 纯科研统计图 / 技术路线图：仍由 `sci-data-plot`（matplotlib/seaborn）与 `sci-diagram`（TikZ）主导。

---

## 步骤一：选定主视觉范式（Paradigm Selector）

开始编码或制版前，先根据载体与受众选定 **1 个主范式**（可局部吸收另一范式的特定技法，但禁止无原则拼贴）：

| 主范式 | 适用场景 | 核心工程特征 | 必须规避的误区 |
|---|---|---|---|
| **Google M3 Expressive** | 跨端应用、内容型 Web、产品/方案/通用汇报 PPT | 感知对比度数学保底（HCT / `oklch`）、5 级 `Surface Container` 分层、状态层半透明叠加、可打断双轨弹簧、大胆形态反馈 | 过度圆角与过松留白导致高密度桌面控制台效率下降 |
| **Apple HIG / Keynote / Liquid Glass** | 展示型官网、个人作品集、发布会/高管演讲 PPT、轻量悬浮控件 | 大留白叙事、连续曲率与同心圆角（`R_outer = R_inner + padding`）、光学字号缩放、仅在悬浮 Chrome 层审慎使用折射玻璃 | 把半透明玻璃用于长文阅读区或复杂背景之上，导致文字对比度崩塌 |
| **Linear / Vercel / Stripe** | 开发者工具、深色控制台、技术架构 PPT、SaaS 数据面板 | 带微弱色偏的中性灰（Tinted Neutrals）、`1px` 半透明 Hairline 细线替代重阴影、单色阶画布 + 1 个主强调色、紧致负字距标题、高频交互零冗余动效 | 纯死黑 `#000` 配纯白 `#FFF`、过度追求低对比“性冷淡灰”导致可读性受损 |

---

## 步骤二：七条跨媒介铁律（Web 与 PPT 通用）

1. **对比度靠明度差数学保底**：正文与背景对比度 `≥ 4.5:1`（`ΔTone ≥ 50`），大标题与核心图标 `≥ 3:1`（`ΔTone ≥ 40`），不凭肉眼直觉配文字色。
2. **用色阶与 Hairline 取代脏阴影**：用 2–5 级微差表面色阶（Surface）和 `1px` 半透明细线构建层级，淘汰浓重模糊 `box-shadow` 与满屏高对比灰色实线框。
3. **禁止纯死黑与纯死白硬撞，深色必做抗光晕**：深色画布用带微弱冷/暖偏的近黑（如 `#08090A` / Tone 4–12），正文降亮至 `#EDEDED`~`#F2F3F5` 或调低 `GRAD`/微降字重以抵消人眼光晕（Halation）。
4. **光学对齐优先于机械居中**：带前置图标按钮须用非对称内边距；嵌套圆角严格遵守同心公式 `R_outer = R_inner + padding`；数字、表格、指标卡强制开启 `tabular-nums`。
5. **严控工具壳（Chrome）与画布（Canvas）信噪比**：工具栏与辅助信息主动降饱和度退居二线；单屏或单页 PPT 只允许 1 个最高级视觉锚点与 1 个主强调色。
6. **动效服务于空间因果与可打断性**：位移/缩放/形变使用允许克制回弹且可随时打断的 Spatial Spring；颜色与透明度使用临界阻尼（`1.0`）Effects Spring，绝不过冲；高频操作压缩至 `0–120ms`。
7. **用尺度对比、光影材质与非对称节奏制造视觉张力**：禁止均等尺寸教科书九宫格与无起伏平铺；善用 Hero 锚点面积差、倒角边缘高光（Specular Rim）、微胶片颗粒与摄影级明暗构图，展示页坚决“去说教化”。

---

## 步骤三：按任务加载参考手册（Progressive Disclosure）

按当前任务类型按需读取对应手册，无需一次全量加载：

| 任务需求 | 必读参考文件 | 核心内容 |
|---|---|---|
| 配色体系、深浅模式、表面分层、玻璃材质 | [references/color-and-surface.md](./references/color-and-surface.md) | HCT/`oklch`、M3 5 级 Surface Tone、State Layers、Tinted Neutrals、Liquid Glass 护栏与 CSS Token |
| 字体排印、中英混排、光学补偿、圆角与热区 | [references/typography-and-optics.md](./references/typography-and-optics.md) | `GRAD`/`opsz` 防抖与抗光晕、Noto/动态子集、同心圆角、非对称按钮、48dp/44px 热区解耦 |
| Web 前端架构、Design Tokens、弹簧动效与性能 | [references/web-engineering.md](./references/web-engineering.md) | 三层 Token 管道、双轨弹簧参数与 CSS `linear()`、可打断交互、原生 Web API、CWV 与 Canvas/WebGL |
| PPT / 16:9 幻灯片母版、Bento 网格与工具落地 | [references/ppt-presentation.md](./references/ppt-presentation.md) | 三大范式转译、16:9 尺寸/字阶/文本预算、中英混排方案、`python-pptx` 与 HTML Slides 规范 |
| 高级海报感、艺术指导、Bento 视觉张力与摄影光影材质 | [references/editorial-art-direction.md](./references/editorial-art-direction.md) | GitHub 一线范本、瑞士海报尺度对比、非对称 Hero Bento、倒角边缘高光、胶片微颗粒与明暗调色 |
| 交付前验收、界面体检、祛除 AI 模板腔 | [references/audit-checklist.md](./references/audit-checklist.md) | 高危反模式黑名单、Web 10 项量化自检、PPT 10 项量化自检 |

---

## 步骤四：四阶段交付工作流

1. **阶段 1 — 定调与建基**：确认载体（Web / PPT）与唯一主范式，先落地颜色 Token、字体阶梯与网格安全边距，再开始画组件或写页面。
2. **阶段 2 — 骨架与信噪比控制**：建立明确的 Z 轴表面层级，确保标题、核心视觉锚点、辅助文本在 3 秒内可分辨主次。
3. **阶段 3 — 光学与物理打磨**：检查同心圆角、图标光学边距、数字等宽、暗黑抗光晕，以及弹簧可打断性与合成层动画性能。
4. **阶段 4 — 强制门禁验收**：对照 [references/audit-checklist.md](./references/audit-checklist.md) 逐项核查（PPT 须导出渲染图抽检排版与文字截断，Web 须核验浅/深模式、缩放与交互响应），修复全部高危项后再交付。

### 存量页面改版强制拆骨协议（Redesign Protocol）

如果是基于已有页面/源码做视觉升级，**禁止只在原 DOM 上“换黑底、加毛玻璃、改字号”**：
1. **先拆大长卡**：把包揽一切的套娃大框拆成 3–6 块独立的模块化 Bento 卡片（`gap: 12–16px`）。
2. **合并重复数据**：同一组指标在页面不同区块重复出现 ≥ 2 次时，必须合并为单点视图；圆环图中心放核心数值/百分比，禁止放空洞标签。
3. **剥离强调色撞车**：主 Hero 指标颜色必须与分类色（如营养素/标签色）完全分离。
4. **轻量化 Chrome**：剥掉顶栏左右按钮的实心大灰圆饼底，改为轻盈图标 + `44px` 隐形热区（或高透液态玻璃胶囊）。

---

## 即插即用高频核心参数速查（跨媒介零衰减）

| 机制 | 核心参数（完整模板见 `references/`） |
|---|---|
| **Dark Liquid Glass 四件套** | `fixed` 低亮环境光场（12%–18% 暖/冷光晕 + `#05070C`）→ 顶栏 `blur(24px) saturate(190%)` → 主卡深烟熏 `blur(26px) saturate(175%)` + `inset 0 1px 0 rgba(255,255,255,0.22)` → 子格 `rgba(255,255,255,0.045)`（**禁止双层 `blur`**） |
| **同心圆角与光学补偿** | `R_inner = max(4px, R_outer - padding)`；带图标按钮图标侧内边距收窄 25%–33%；小图标视觉 `20–24px` + 隐形热区 `≥ 44×44px`；数值开启 `tabular-nums` |
| **移动端（375–430px）红线** | 7 列月历只留日期 + 状态圆点（禁塞多行 `<10px` 蚂蚁字）；2×2 指标格须同构无底部孤行尾巴；列表单条去重复热量回声，禁末尾数字折成“寡妇行” |

---

## 视觉标杆示例（Visual Benchmarks）

开启高水准 Web、海报或 PPT 视觉任务前，可直接用 `read_file` 查看内置的两张双主题 Bento 标杆图，作为视觉密度、对比度与版式节奏的锚点：

- [assets/showcase-gallery-dark.jpg](./assets/showcase-gallery-dark.jpg) — 深色画廊艺术指导 Bento 标杆（不对称 Hero、CNC 倒角高光、Liquid Glass 折射、瑞士朱红尺度对比、16:9 象牙白 Keynote 灯箱）
- [assets/showcase-spec-light.png](./assets/showcase-spec-light.png) — 浅色设计工程规范速览标杆（M3 五级色阶、同心圆角、非对称按钮内边距、48dp 热区、双轨弹簧与 Web/PPT 样板）
