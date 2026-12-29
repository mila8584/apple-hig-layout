# apple-hig-layout

An AI Agent Skill distilling Apple's **Human Interface Guidelines — Layout** (`developer.apple.com/design/human-interface-guidelines/layout`, verified against Apple DocC data updated 2026-09-09) for designing and auditing UI structure, spatial hierarchy, and cross-device adaptability.

> **Scope split:** This skill covers **layout structure and adaptability** (visual hierarchy, grouping, progressive disclosure, content-vs-chrome separation, safe areas, layout guides, size classes, Dynamic Type reflow, RTL, and platform geometry). Pair it with `apple-liquid-glass` when you also need Liquid Glass surface materials, refraction, type scales, and system colors.

## What's Included

```text
apple-hig-layout/
├── SKILL.md                     # Core workflow, universal layout rules, and audit checklist
└── references/
    ├── platforms.md             # Platform rules: iOS/iPadOS, macOS, tvOS (2–9 col grids & 60/80pt safe area), visionOS (60pt control spacing, spatial comfort), watchOS
    └── implementation.md        # SwiftUI, UIKit, AppKit, WatchKit, Unity APIs + Web CSS structural equivalents
```

### Highlights
- **Visual hierarchy**: Reading-order priority (top-leading), peer alignment vs. subordinate indentation, deliberate grouping, and progressive disclosure.
- **Content vs. chrome**: Edge-to-edge full-bleed canvases, floating chrome with scroll edge effects, and background extension effects (flip + blur) when hero artwork meets a sidebar or inspector.
- **Space-driven adaptability**: Branching on horizontal/vertical **Size Classes** (all 4 compact/regular combinations) rather than device idiom or orientation; Dynamic Type reflow and vertical stacking; RTL logical layout; non-distorting full-bleed artwork scaling.
- **Exact official platform metrics (no invented rules)**:
  - **tvOS**: 60 pt top/bottom & 80 pt side safe areas, focus padding, and the official 2-column to 9-column grid specification table.
  - **visionOS**: Resizable windows/volumes, min/max ergonomics, inline 3D inset rules, adjacent windows vs. ornaments, 60 pt control center-to-center spacing, and Look to Scroll.
  - **watchOS**: Max 3 glyph buttons or 2 short-label text buttons per row, vertical Digital Crown scrolling, and wrist-flip autorotation.
  - **macOS**: Avoiding bottom-edge controls/critical info and respecting the top camera housing safe area.

## Installation

### Via Skills CLI
```bash
npx skills add mila8584/apple-hig-layout
```

### Manual Installation
Copy `SKILL.md` and `references/` into your agent's skills directory:

- **Antigravity (Global):** `~/.gemini/config/skills/apple-hig-layout/`
- **Claude Code (Global):** `~/.claude/skills/apple-hig-layout/`
- **Project-local:** `.agents/skills/apple-hig-layout/`

## Provenance

Content is distilled from Apple's official Human Interface Guidelines (`Layout`, `Scroll views`, and `Spatial layout`). Apple, iOS, iPadOS, macOS, tvOS, visionOS, and watchOS are trademarks of Apple Inc. This repository is an independent agent-skill reference and is not affiliated with Apple.
