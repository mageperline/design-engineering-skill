# Web 前端工程、Design Token 与物理动效（Web Engineering）

## 1. 三层 Design Token 管道

消灭“设计稿一套、业务 CSS 写死十六进制和魔法数字”的交付断层，所有工程样式按三层结构组织：

```text
Reference Tokens (--ref-*)   ── 原始色板、基础字阶、圆角与间距刻度
        ↓ 语义映射
System Tokens (--sys-*)      ── surface / text-primary / accent / border-hairline
        ↓ 组件绑定
Component Tokens (--comp-*)  ── button-bg / card-radius / nav-height
```

**工程铁律**：
- 业务组件内**禁止硬编码裸色值**、随机阴影字符串和任意像素间距（如 `13px`、`27px`）。
- 间距统一落在 **4px 基准 / 8px 主栅格**（`4, 8, 12, 16, 24, 32, 48, 64`）。
- 组件通过修改 System Token 即可自动适配浅色、深色或高对比主题，无需逐个组件重写样式。

---

## 2. 双轨弹簧物理动效（Material 3 Expressive）

放弃全局统一 `transition: all 0.3s ease`。按属性物理本质拆成两条弹簧轨道：

### 2.1 参数标定表

| 动效轨道 | 管辖属性 | 阻尼（Damping） | 刚度（Stiffness） | 典型应用场景 |
|---|---|---:|---:|---|
| **Spatial Fast** | 位移 / 缩放 / 旋转 / Shape Morphing | `0.6` | `800` | 开关、按钮按压形变、标签切换 |
| **Spatial Default** | 同上（允许克制物理回弹） | `0.8` | `380` | 侧边栏、底部抽屉、菜单展开 |
| **Spatial Slow** | 同上 | `0.8` | `200` | 整页/大容器转场 |
| **Effects Fast** | **颜色 / 透明度**（严禁过冲） | **`1.0`** | `3800` | Hover 高亮、图标颜色变化 |
| **Effects Default** | 同上（临界阻尼） | **`1.0`** | `1600` | 标准淡入淡出、背景渐变 |
| **Effects Slow** | 同上 | **`1.0`** | `800` | 全屏遮罩渐变 |

**为什么 Effects 必须锁定阻尼 `1.0`**：透明度或背景色一旦出现弹簧过冲，在人眼里不是“Q 弹”，而是渲染闪烁 Bug。

### 2.2 纯 CSS `linear()` 弹簧模板

无需加载重型 JS 动画库即可在合成线程跑出弹簧手感：

```css
:root {
  /* 近似 Spatial Spring（克制微回弹，适合位移/缩放/胶囊形变） */
  --ease-spatial-spring: linear(
    0, 0.009, 0.035 2.1%, 0.141 4.4%, 0.723 12.9%, 0.938 16.7%,
    1.017, 1.041 21.8%, 1.038 25.4%, 1.008 32.8%, 0.996 40.4%,
    1.001 54.6%, 1
  );
  /* 临界阻尼 Effects 曲线（零过冲，适合颜色/透明度） */
  --ease-effects-damped: cubic-bezier(0.2, 0, 0, 1);
}
```

- **何时用 CSS `linear()`**：预设起点与终点的状态切换（按钮按压、弹窗显隐、Shape Morphing 圆角过渡）。
- **何时用 JS 物理驱动（WAAPI / Motion）**：拖拽手势（Drag-to-dismiss）、跟随指针、需要读取实时瞬时速度并无缝接管轨迹的场景。

---

## 3. 交互手感四大铁律（融合 Rauno Freiberg & Emil Kowalski）

1. **可打断性（Interruptibility）**：
   - **严禁**设置 `isAnimating` 锁或全局 `pointer-events: none` 阻止用户点击。
   - 动画运行到 40% 时用户反向操作，元素必须**从当前毫秒的实际位置与速度向量直接折返**，不可闪回起点。
2. **高频操作消除多余动画**：
   - 命令面板（`Cmd+K`）、右键菜单、高频 Tab 切换等每日触发上百次的组件，过长动画会变成认知税。保持 **瞬时或极短响应（`0–120ms`）**，把存在感留给真正需要空间引导的转场。
3. **只动画 GPU 合成层属性**：
   - 仅动画 `transform`、`opacity`、`clip-path`、`filter`（慎用大面积模糊动画）和 `border-radius`（适度）。
   - **禁止**在动画中修改 `width`、`height`、`top`、`left`、`margin`，避免每帧触发浏览器 Layout 重排。
4. **减少动态偏好兜底**：
   ```css
   @media (prefers-reduced-motion: reduce) {
     *, *::before, *::after {
       animation-duration: 0.01ms !important;
       transition-duration: 120ms !important;
       transition-timing-function: linear !important;
     }
   }
   ```

---

## 4. 现代 Web 原生平台能力优先清单

能用浏览器原生合成层能力解决的，不堆叠冗余第三方 JS 运行时（注意配合特性检测做渐进增强）：

| 原生特性 | 解决的传统痛点 | 工程收益 |
|---|---|---|
| **View Transitions API** | 跨状态/跨路由列表项与卡片形变动画 | 原生截屏插值，代码极简且流畅 |
| **Scroll-driven Animations** | 视差、进度条、吸顶缩放依赖 `scroll` 事件掉帧 | 脱离主线程，在合成线程以高刷运行 |
| **CSS Anchor Positioning + Popover API** | Tooltip / 下拉菜单依赖 Popper.js 算坐标和防溢出 | 原生自动避让视口边界与层级管理 |
| **Container Queries (`@container`)** | 卡片组件在侧栏与主区复用时样式写死 | 组件真正按自身容器宽度自适应 |
| **Speculation Rules API** | 多页应用点击跳转白屏等待 | 悬停或高概率下一跳页面后台预渲染 |

---

## 5. 性能门槛与超大规模画布架构

1. **Core Web Vitals 体验硬门槛**（卡顿会直接毁掉一切视觉精致感）：
   - **LCP `< 2.5s`**（首屏核心内容就位）
   - **INP `< 200ms`**（每次点击/输入到下一帧绘制的响应延迟，重交互工具建议压在 `< 100ms`）
   - **CLS `< 0.1`**（预留图片/字体/异步骨架屏尺寸，零布局跳动）
2. **工具壳（Chrome）与画布（Canvas）分层**：
   - 工具栏、侧边栏、属性面板属于工具壳，饱和度压低退居二线；用户正在编辑或浏览的内容画布占据绝对视觉权重。
3. **海量节点画布的降维思路**：
   - 面对超长富文本、万级节点或高精度地图，参考 **Google Docs（Canvas 渲染 + 实时同步无障碍影子 DOM）** 与 **Google Maps（WebGL 矢量瓦片分级渲染与动态降噪）**——用虚拟滚动、Canvas 或 WebGL 卸掉 DOM 树压力，同时绝不丢弃键盘导航与屏幕阅读器语义。
