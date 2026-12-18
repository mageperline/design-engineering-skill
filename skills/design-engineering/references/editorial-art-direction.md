# 海报级艺术指导与摄影光影转译（Editorial Art Direction）

融合 GitHub 一线设计工程库（`anthropics/skills/frontend-design`、`vercel-labs/web-interface-guidelines`、`pbakaus/impeccable`、`bentogrids.com`）、瑞士国际主义海报（Josef Müller-Brockmann）、工业克制美学（Dieter Rams / 原研哉 / Teenage Engineering）与杂志摄影光影语言，解决“规整但平庸的教科书风”。

---

## 1. GitHub 一线工程库的核心共识

1. **先选鲜明视觉人格，拒绝“安全但无聊”**：
   - `frontend-design` 的第一条禁令就是回避“均等尺寸白底卡片 + 蓝紫渐变 + 通用系统字体”。开工前必须明确视觉张力来源（瑞士海报大字裁切 / 影院级明暗对比 / 工业仪器精密感 / 编辑部杂志留白）。
2. **Bento 网格的面积即叙事权重（Apple M4 / `bentogrids.com` 法则）**：
   - **禁止**把所有模块做成 1:1 均等小卡片。
   - **必须**用面积编码信息层级：设定 **1 个主视觉锚点（Hero Tile，占 35%–45% 版面面积）** 承载核心情绪与主产品/摄影，其余功能、参数与微观细节作为 `1×1`、`2×1` 或细长条带环绕辐射。
3. **隐形细节去躁（`vercel-labs/web-interface-guidelines`）**：
   - 装饰性光晕、背景颗粒与网格底纹一律设置 `pointer-events: none`。
   - 严格清理多余边框和冗余修饰文字，让每块区域的视线停留时间控制在 1 秒内。

---

## 2. 海报构图与工业克制法则

1. **极端尺度对比（Swiss Scale Contrast）**：
   - 不要用只差 2–4px 的标题和副标题。像瑞士海报那样，用 `72px–120px` 的巨型数字/汉字作为结构雕塑（甚至允许刻意裁切边缘出血），搭配 `11px` 精细等宽技术注解，瞬间拉开视觉纵深。
2. **负空间即结构（Negative Space as Architecture）**：
   - 借鉴原研哉与安藤忠雄的光影留白：空出来的深色阴影区或暖白纸面不是“没填满”，而是用来承托主视觉呼吸和视线着陆的物理画框（留白占单块 `≥ 40%`）。
3. **单色高纯度海报点题（Surgical Chromatic Punch）**：
   - 中性画布（深黑钛金 / 暖象牙白）占 85%–90%，仅用 **1 块高纯度色彩**（如瑞士国际朱红 `#E8461E` 或光学钴蓝 `#2563EB`）承担视觉爆破点。
4. **工业设计诚实触感（Dieter Rams / Teenage Engineering）**：
   - 少装饰、重材质；用细腻的刻度、单点指示灯、精密对齐的微标签表达专业仪器的信任感。

---

## 3. 把摄影光影语言直接写进 CSS 与视觉层

| 摄影语言 | UI / 海报工程转译 | 直接可用的 CSS / SVG 实现 |
|---|---|---|
| **Chiaroscuro（明暗对照）** | 深色 OLED 画布（`#050608`）+ 局部定向柔光聚光灯，杜绝平庸的全局平均照亮 | `radial-gradient(ellipse at 50% 0%, rgba(99,102,241,0.12), transparent 65%)` |
| **Specular Rim Light（倒角边缘高光）** | 用 `1px` 左上亮→右下暗渐变遮罩边框，模拟阳极氧化铝或切割玻璃的物理倒角反光 | 见下方 CSS Specular Border 模板 |
| **Analog Film Grain（微胶片颗粒）** | 全幅叠加 `2%–3.5%` SVG `feTurbulence` 细噪点，消灭数字渐变色带与塑料感 | 见下方 SVG Grain Overlay 模板 |
| **Cinema Color Grading + Scrim** | 混排多张摄影图时锁定统一色温；文字叠在照片上必须加局部暗化 Scrim 保底对比度 | `linear-gradient(180deg, rgba(5,6,8,0.2) 40%, rgba(5,6,8,0.85) 100%)` |

### 3.1 CNC 倒角边缘高光边框（Specular Rim Border）

```css
.specular-tile {
  position: relative;
  border-radius: 22px;
}
.specular-tile::before {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1px;
  background: linear-gradient(
    135deg,
    rgba(255, 255, 255, 0.24) 0%,
    rgba(255, 255, 255, 0.04) 42%,
    rgba(255, 255, 255, 0.10) 100%
  );
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
}
```

### 3.2 胶片微颗粒层（Analog Film Grain）

```css
.film-grain-overlay {
  position: fixed;
  inset: 0;
  pointer-events: none;
  opacity: 0.03;
  mix-blend-mode: overlay;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
}
```

---

## 4. “去说教化”视觉信息密度法则

展示型海报、官网首屏与 Keynote PPT 切忌把卡片写成密密麻麻的说明书：
- **1 个强视觉主体**（实拍/3D/巨型数字/精密波形，占卡片 60%–75% 视觉体积）
- **1 个短锚点标题**（≤ 8 个汉字，衬线体或紧致无衬线大字）
- **1 行克制微注**（`11px` 等宽参数或关键结论，绝不写整段解释）
