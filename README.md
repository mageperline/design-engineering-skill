[English](./README.en.md) | **简体中文**

# design-engineering-skill

把 **Google (Material 3 Expressive)**、**Apple (HIG / Keynote / Liquid Glass)**、**Linear / Vercel / Stripe** 以及**瑞士国际主义海报与摄影光影语言**沉淀为可执行的跨 Agent 工程规范（支持 Antigravity、Claude Code、Cursor、Codex）。

## 视觉标杆示例（Visual Showcases）

### 1. 深色画廊艺术指导版（不对称 Hero × 瑞士海报尺度 × 摄影明暗构图）

![Design Engineering Dark Gallery Bento](./assets/showcase-gallery-dark.jpg)

### 2. 浅色设计工程规范速览（M3 色阶 × 同心圆角 × 非对称热区 × Web/PPT 样板）

![Design Engineering Light Spec Sheet](./assets/showcase-spec-light.png)

## 解决什么问题

AI 写出的前端界面或生成的 PPT 往往陷入“蓝紫渐变 + 三栏均等白卡 + 浓黑投影 + 失控字体”的模板腔。本 Skill 把一线产品团队的隐形设计工程细节拆解成硬数值、CSS/Token 骨架、16:9 幻灯片版式红线与交付前自检门禁：

- **感知色彩与表面层级**：Google HCT / `oklch` 对比度数学保底（`ΔTone ≥ 40/50`）、5 级 `Surface Container` 替代脏阴影、`8%/10%/16%` State Layers、**Apple 暗色 Liquid Glass 四件套物理配方**（固定环境光场 + `blur(24–26px) saturate(175–190%)` + 镜面高光 + 三层分工）。
- **字体工程与光学对齐**：`GRAD` 轴悬停防抖、深色模式抗光晕补偿、`tabular-nums`、Apple 同心圆角公式（`R_outer = R_inner + padding`）、非对称图标按钮内边距与 `≥ 48dp / 44px` 隐形热区解耦。
- **双轨物理动效与现代 Web**：Spatial（可打断回弹）vs Effects（临界阻尼 `1.0` 零闪烁）弹簧体系、CSS `linear()`、View Transitions / Anchor Positioning 原生能力与 Chrome/Canvas 架构准则。
- **16:9 幻灯片与 Bento 汇报系统**：Action Title 结论句、安全边距、字阶与单页字数预算、投影防吃色保护、`python-pptx` 与 HTML Slides（Slidev/Reveal.js）落地规范。
- **改版拆骨协议、移动端仪表盘门禁与艺术指导**：存量页面强制结构减法、375–430px 窄屏数据仪表盘 6 项专属红线、不对称 Hero Bento、CNC 倒角边缘高光与 10 项量化自检。

---

## 模块结构（Progressive Disclosure）

主路由 [SKILL.md](./skills/design-engineering/SKILL.md) 保持精简，按任务按需加载 6 份专题手册：

| 文件 | 涵盖内容 |
|---|---|
| [SKILL.md](./skills/design-engineering/SKILL.md) | 范式选择器（M3E / Apple / Linear）、七条跨媒介铁律、四阶段交付流 |
| [color-and-surface.md](./skills/design-engineering/references/color-and-surface.md) | HCT/`oklch`、M3 五级 Surface Tone、State Layers、Tinted Neutrals 与双主题 CSS Token |
| [typography-and-optics.md](./skills/design-engineering/references/typography-and-optics.md) | 可变字体防抖与抗光晕、Noto/动态子集、同心圆角、非对称按钮、48dp 热区扩展 |
| [web-engineering.md](./skills/design-engineering/references/web-engineering.md) | 三层 Token 管道、双轨弹簧参数与 CSS `linear()`、可打断交互、原生 Web API、CWV |
| [ppt-presentation.md](./skills/design-engineering/references/ppt-presentation.md) | 三大范式幻灯片转译、16:9 硬尺寸与字阶、中英混排、`python-pptx` / HTML Slides 规范 |
| [editorial-art-direction.md](./skills/design-engineering/references/editorial-art-direction.md) | GitHub 一线范本精华、瑞士海报尺度对比、摄影明暗/倒角高光/胶片颗粒转译 |
| [audit-checklist.md](./skills/design-engineering/references/audit-checklist.md) | 9 项高危反模式黑名单 + Web 10 项 & PPT 10 项量化交付门禁 |

---

## 安装方式

### Antigravity（作为全局插件）

```bash
git clone https://github.com/mageperline/design-engineering-skill.git ~/.gemini/config/plugins/design-engineering
```

Windows PowerShell：

```powershell
git clone https://github.com/mageperline/design-engineering-skill.git "$env:USERPROFILE\.gemini\config\plugins\design-engineering"
```

### Claude Code / Cursor / Codex（项目级或全局 Skill）

将仓库内的 `skills/design-engineering` 目录复制到目标项目的 `.agents/skills/design-engineering`（或全局 `~/.claude/skills/design-engineering`）：

```bash
git clone https://github.com/mageperline/design-engineering-skill.git /tmp/design-engineering-skill
cp -r /tmp/design-engineering-skill/skills/design-engineering .agents/skills/design-engineering
```

---

## 示例提示词

- `按 Google + Apple + Linear 设计工程规范优化这个 Web 页面的色彩、排版与交互细节`
- `用设计工程规范为这套技术/产品汇报 PPT 设计色阶系统、Bento 母版与视觉节奏`
- `对当前界面或 PPT 做一次设计工程审计，找出光学对齐、对比度、动效与信息密度的扣分项`

## License

[MIT](./LICENSE) © 2026 mageperline
