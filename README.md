# apple-hig-layout

[繁體中文](#繁體中文) | [English](#english)

---

## 繁體中文

這是一份整理自 Apple 官方 **Human Interface Guidelines — Layout（人機介面指南：版面配置）**（對應 Apple 官方 DocC 2026-09-09 更新版）的 AI Agent Skill，專門用來協助設計與審查 UI 的版面結構、空間層級與跨裝置適配能力。

> **定位與分工：** 本 Skill 專注於**版面結構與自適應規則**（視覺層級、分組、漸進式揭露、內容與控制項分離、Safe Area、Layout Guides、Size Classes、Dynamic Type 動態字級重排、RTL 與各平台幾何規格）。若同時需要 Liquid Glass 材質、折射、字級階梯與系統配色，建議搭配 `apple-liquid-glass` 一起使用。

### 收錄內容

```text
apple-hig-layout/
├── SKILL.md                     # 核心工作流程、通用版面原則與設計審查檢核表
└── references/
    ├── platforms.md             # 各平台專屬規格：iOS / iPadOS、macOS、tvOS（2～9 欄格線與 60/80pt 安全區）、visionOS（60pt 控制項間距與空間舒適度）、watchOS
    └── implementation.md        # SwiftUI、UIKit、AppKit、WatchKit、Unity 對應 API 與 Web CSS 結構對照表
```

### 核心重點
- **視覺層級（Visual Hierarchy）**：依閱讀順序（上到下、前導側到尾隨側）排列核心資訊、以對齊區分同級項目、以縮排表達從屬關係，並善用留白、容器或分隔線分組與漸進式揭露（Progressive Disclosure）。
- **內容與控制項分離（Content vs. Chrome）**：背景、全螢幕圖像與捲動畫布延伸至滿版邊緣；導覽與工具列浮於內容上層，改用 Scroll Edge Effect 取代實心色條，並在側邊欄遮擋主體圖像時採用 Background Extension Effect（鏡像翻轉並模糊延伸）。
- **以可用空間驅動適配（Adaptability & Size Classes）**：依據水平／垂直 **Size Classes**（4 種 Compact / Regular 組合）決定版面，而非寫死裝置型號或直橫向；完整支援 Dynamic Type 文字放大自動換行與垂直堆疊、RTL 鏡像與不變形滿版背景縮放。
- **嚴格對應官方數值（不捏造規範）**：
  - **tvOS**：上下 `60 pt`、左右 `80 pt` 防 Overscan 安全區、Focus 聚焦放大間距，以及官方 2 欄至 9 欄 Grid 寬度與間距表。
  - **visionOS**：支援自由縮放與符合人體工學的 min/max 限制、2D 視窗內嵌 3D 規範、輔助內容改用相鄰視窗（而非 Ornament）、控制項中心距至少 `60 pt` 與 Look to Scroll。
  - **watchOS**：單列最多 3 個圖示按鈕或 2 個短文字按鈕、Digital Crown 垂直捲動，以及展示 QR Code／圖片時的翻腕自動旋轉。
  - **macOS**：避免將關鍵資訊或控制項放在視窗底緣，並避開螢幕頂端相機瀏海安全區。

### 安裝方式

#### 使用 Skills CLI
```bash
npx skills add mila8584/apple-hig-layout
```

#### 手動安裝
將 `SKILL.md` 與 `references/` 複製到您的 AI Agent Skills 目錄：

- **Antigravity（全域）**：`~/.gemini/config/skills/apple-hig-layout/`
- **Claude Code（全域）**：`~/.claude/skills/apple-hig-layout/`
- **專案專屬**：`.agents/skills/apple-hig-layout/`

---

## English

An AI Agent Skill distilling Apple's **Human Interface Guidelines — Layout** (`developer.apple.com/design/human-interface-guidelines/layout`, verified against Apple DocC data updated 2026-09-09) for designing and auditing UI structure, spatial hierarchy, and cross-device adaptability.

> **Scope split:** This skill covers **layout structure and adaptability** (visual hierarchy, grouping, progressive disclosure, content-vs-chrome separation, safe areas, layout guides, size classes, Dynamic Type reflow, RTL, and platform geometry). Pair it with `apple-liquid-glass` when you also need Liquid Glass surface materials, refraction, type scales, and system colors.

### What's Included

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

### Installation

#### Via Skills CLI
```bash
npx skills add mila8584/apple-hig-layout
```

#### Manual Installation
Copy `SKILL.md` and `references/` into your agent's skills directory:

- **Antigravity (Global):** `~/.gemini/config/skills/apple-hig-layout/`
- **Claude Code (Global):** `~/.claude/skills/apple-hig-layout/`
- **Project-local:** `.agents/skills/apple-hig-layout/`

## Provenance

Content is distilled from Apple's official Human Interface Guidelines (`Layout`, `Scroll views`, and `Spatial layout`). Apple, iOS, iPadOS, macOS, tvOS, visionOS, and watchOS are trademarks of Apple Inc. This repository is an independent agent-skill reference and is not affiliated with Apple.
