**English** | [简体中文](./README.md)

# design-engineering-skill

A cross-agent Design Engineering skill (for **Antigravity, Claude Code, Cursor, and Codex**) distilling production practices from **Google (Material 3 Expressive)**, **Apple (HIG / Keynote / Liquid Glass)**, **Linear / Vercel / Stripe**, **Swiss International Typographic Style**, and **editorial studio photography** into executable rules for Web UI and 16:9 presentations.

## Visual Showcases

### 1. Dark Gallery Art Direction (Asymmetric Hero × Swiss Scale × Editorial Lighting)

![Design Engineering Dark Gallery Bento](./assets/showcase-gallery-dark.jpg)

### 2. Light Engineering Spec Sheet (M3 Surface Ramp × Concentric Radii × 48dp Hit Targets × Web/PPT)

![Design Engineering Light Spec Sheet](./assets/showcase-spec-light.png)

## Why This Skill

Unconstrained LLM outputs often converge on generic templates—garish blue-purple gradients, uniform card grids, heavy black shadows, and layout-shifting typography. This skill replaces vague aesthetic adjectives with measurable engineering tolerances, copy-ready CSS/token templates, 16:9 slide budgets, and deterministic audit gates:

- **Perceptual Color & Surface Elevation**: HCT / `oklch` contrast math (`ΔTone ≥ 40` for `3:1`, `≥ 50` for `4.5:1`), 5-tier Material 3 `Surface Container` ramps replacing heavy drop shadows, tokenized State Layers (`8% / 10% / 16%`), and a complete **Dark Liquid Glass physical recipe** (fixed ambient light field + `blur(24–26px) saturate(175–190%)` + specular top highlights + 3-tier hierarchy).
- **Typography & Optical Compensation**: Zero-reflow `GRAD` hover shifts, dark-mode halation compensation, `tabular-nums`, Apple concentric radii (`R_outer = R_inner + padding`), asymmetric leading-icon button padding, and `≥ 48dp / 44px` hit-target decoupling.
- **Dual-Track Spring Physics & Modern Web**: Spatial (interruptible overshoot) vs. Effects (critically damped `1.0` zero-flicker) springs, CSS `linear()`, native View Transitions / Anchor Positioning, and Core Web Vitals (`INP < 200ms`) architecture.
- **16:9 Slides & Bento Systems**: Action Titles, safe margins, minimum type scales (`≥ 14–16pt` body), projector contrast hardening, and implementation specs for both `python-pptx` and HTML Slides (Slidev / Reveal.js).
- **Redesign Protocol, Mobile Dashboard Gates & Art Direction**: Forced structural subtraction for existing UI redesigns, 6 narrow-screen (`375–430px`) data-dashboard gates, asymmetric Hero Bento, CNC specular rim borders, and 10-point Web / PPT checklists.

---

## Structure (Progressive Disclosure)

[SKILL.md](./skills/design-engineering/SKILL.md) acts as a lightweight router and loads the 6 focused reference manuals only when needed:

| File | Coverage |
|---|---|
| [SKILL.md](./skills/design-engineering/SKILL.md) | Paradigm selector (M3E / Apple / Linear), 7 cross-medium rules, 4-phase delivery workflow |
| [color-and-surface.md](./skills/design-engineering/references/color-and-surface.md) | HCT/`oklch`, M3 5-tier Surface Tones, State Layers, Tinted Neutrals, dual-theme CSS tokens |
| [typography-and-optics.md](./skills/design-engineering/references/typography-and-optics.md) | Variable font anti-reflow & anti-halation, Noto/subsetting, concentric radii, asymmetric buttons, 48dp hit targets |
| [web-engineering.md](./skills/design-engineering/references/web-engineering.md) | 3-tier Token pipeline, dual-track springs & CSS `linear()`, interruptible motion, native Web APIs, CWV |
| [ppt-presentation.md](./skills/design-engineering/references/ppt-presentation.md) | Paradigm translation for slides, 16:9 margins & type budgets, CJK/Latin pairing, `python-pptx` & HTML Slides |
| [editorial-art-direction.md](./skills/design-engineering/references/editorial-art-direction.md) | GitHub design-engineering synthesis, Swiss poster scale contrast, chiaroscuro/specular rim/film-grain CSS |
| [audit-checklist.md](./skills/design-engineering/references/audit-checklist.md) | 9 high-severity anti-patterns + 10-point Web & PPT quantitative checklists |

---

## Installation

### Antigravity (Global Plugin)

```bash
git clone https://github.com/mageperline/design-engineering-skill.git ~/.gemini/config/plugins/design-engineering
```

Windows PowerShell:

```powershell
git clone https://github.com/mageperline/design-engineering-skill.git "$env:USERPROFILE\.gemini\config\plugins\design-engineering"
```

### Claude Code / Cursor / Codex

Copy `skills/design-engineering` into your project's `.agents/skills/design-engineering` (or global `~/.claude/skills/design-engineering`):

```bash
git clone https://github.com/mageperline/design-engineering-skill.git /tmp/design-engineering-skill
cp -r /tmp/design-engineering-skill/skills/design-engineering .agents/skills/design-engineering
```

## License

[MIT](./LICENSE) © 2026 mageperline
