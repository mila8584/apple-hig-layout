# apple-hig-layout

[繁體中文](#繁體中文) | [English](#english)

---

## 繁體中文

這是一份**非官方、由社群獨立整理**的 AI Agent Skill，參考整理自 [Apple 官方 Human Interface Guidelines — Layout](https://developer.apple.com/design/human-interface-guidelines/layout)（對應 Apple DocC 2026-09-09 更新版，並補充 `Scroll views` 與 `Spatial layout` 相關條目）。當您用 AI 設計 App 畫面、規劃響應式網頁版面，或審查現有 UI 的資訊層級與留白結構時，它能讓 Agent 直接依循 Apple 版面邏輯工作，而不是憑印象套用通用排版。

> **定位與分工：** 本 Skill 專注於**版面結構、空間層級與跨裝置適配**（視覺層級、分組、漸進式揭露、內容與控制項分離、Safe Area、Layout Guides、Size Classes、Dynamic Type 動態字級重排、RTL 與各平台幾何規格）。若同時需要 Liquid Glass 玻璃材質、折射、字級階梯與系統配色，建議搭配 `apple-liquid-glass` 一起使用。

> **聲明：** 本專案為獨立整理之參考用 Skill 與原創線框示意圖，**並非 Apple Inc. 官方出品，亦無任何關聯或背書**。Apple、iOS、iPadOS、macOS、tvOS、visionOS、watchOS 與 SwiftUI 等皆為 Apple Inc. 之註冊商標；完整權威規範請以 [Apple Developer 官方文件](https://developer.apple.com/design/human-interface-guidelines/layout) 為準。本儲存庫之原創內容採 [MIT License](./LICENSE) 釋出。

---

### 為什麼需要這份 Skill？

多數 AI 在做「Apple 風格介面」時，常會把版面做成硬邦邦的實心色塊頂部列、寫死手機／平板斷點，或在字體放大與視窗縮放時直接破版。這份 Skill 把 Apple 官方 Layout 指南拆成 **5 步驟設計工作流 + 可逐項核對的 Layout Audit 檢核表**，讓 AI 每次設計或審查都檢查同一套標準：

1. **建立視覺層級**：依閱讀順序（上→下、前導→尾隨）排列核心資訊，用對齊表示同級、用縮排表達從屬，並以漸進式揭露收納次要選項。
2. **分離內容與控制項**：內容與捲動畫布滿版延伸至邊緣，導覽與工具列浮於上層。
3. **以可用空間驅動適配**：改以 Size Classes／容器空間決定版面，而非寫死裝置型號或直橫向。
4. **套用目標平台規範**：針對 iOS、iPadOS、macOS、tvOS、visionOS、watchOS 套用官方專屬限制。
5. **執行 Layout Audit**：輸出前逐項核對安全區、重排、RTL、背景縮放與平台數值。

---

### 核心概念示意圖

#### 1. 內容與控制項分離 × 安全區域（Content vs. Chrome & Safe Area）

Apple 版面的第一個關鍵原則，是讓**背景與捲動內容滿版延伸到視窗邊緣**，再讓工具列、側邊欄與分頁列等控制層浮在內容上方：
- 以 **Scroll Edge Effect**（柔和邊緣漸層）取代在控制項底下墊一條實心色條。
- 當全版延伸會導致側邊欄或檢視器遮住主體圖像時，改用 **Background Extension Effect**（鏡像翻轉並模糊延伸到側邊欄底部）。
- 所有關鍵資訊與可互動控制項都應留在 **Safe Area** 內，避開動態島、相機瀏海、圓角與系統列。

![內容與控制項分離與安全區域結構示意圖](./assets/layout-anatomy.svg)

---

#### 2. 以可用空間決定版面：四種 Size Classes 組合

在 iOS、iPadOS 多工視窗與 macOS iPhone Mirroring 環境下，視窗寬高隨時可能被自由縮放。Apple 強調應以水平與垂直 **Size Classes（`Compact` / `Regular`）**（在 Web 上對應 Container Queries）決定版面密度，而不是判斷「是不是 iPhone」或「是不是橫向」；無論視窗怎麼縮放，**完整功能都不應消失**，只是改變同時顯示的密度（例如在寬畫面將 Tab Bar 轉為 Sidebar）。

![四種 Size Classes 空間矩陣示意圖](./assets/size-classes.svg)

---

#### 3. Dynamic Type 動態字級重排 × 語系方向鏡像（LTR / RTL）

- **Dynamic Type**：使用者調大系統字體時，原本水平並排的項目應自動改為**垂直堆疊**，單行文字容器應允許長高並展開為多行，避免文字被截斷或重疊。
- **RTL 邏輯邊界**：全面使用 `Leading` / `Trailing`（Web CSS 對應 `margin-inline-start`、`padding-inline`、`text-align: start`）取代寫死的 `Left` / `Right`，讓阿拉伯文、希伯來文等由右至左語系能自然鏡像。

![動態字級重排與 RTL 鏡像示意圖](./assets/dynamic-type-rtl.svg)

---

#### 4. 各平台官方關鍵數值規範（不捏造規則）

Apple HIG Layout 刻意不規定通用的 `4pt / 8pt` 間隔或固定像素斷點，但在特定平台上給出了明確的官方數值規範：

![tvOS、visionOS、macOS、watchOS 各平台關鍵數值規範示意圖](./assets/platform-specs.svg)

| 平台 | 官方明確規範重點 |
| :--- | :--- |
| **iOS / iPadOS** | 完整覆蓋 4 種 Size Class 組合；支援多工、Slide Over 與 iPhone Mirroring；寬畫面可將 Tab Bar 轉為 Sidebar |
| **macOS** | 避免將關鍵資訊或控制項放在視窗底緣（易被拖出螢幕下方）；避開頂端相機瀏海安全區；Split View 各欄 Scroll Edge 高度對齊 |
| **tvOS** | 上下安全區 `60 pt`、左右 `80 pt`；Focus 聚焦放大須預留空間；官方 2～9 欄 Grid（欄寬 `860 pt` → `160 pt`，水平欄距 `40 pt`，最小垂直列距 `100 pt`） |
| **visionOS** | 預設支援縮放並設合理 min/max；大尺寸水平置中；2D 視窗內嵌 3D 須內縮；輔助內容放相鄰視窗而非 Ornament；控制項中心距 `≥ 60 pt`；閱讀頁支援 Look to Scroll |
| **watchOS** | 單列最多 `3` 個圖示按鈕或 `2` 個短文字按鈕（預設優先滿寬直排）；Digital Crown 垂直捲動；QR Code／圖片頁面支援翻腕自動旋轉 |

---

### 檔案結構

```text
apple-hig-layout/
├── SKILL.md                     # 核心 5 步驟流程、通用版面準則與 Layout Audit 檢核表
├── assets/
│   ├── layout-anatomy.svg       # 內容 vs 控制項、Scroll Edge、Background Extension、Safe Area 示意圖
│   ├── size-classes.svg         # 四種 Size Classes（Compact / Regular）適配矩陣
│   ├── dynamic-type-rtl.svg     # Dynamic Type 動態字級重排與 LTR / RTL 鏡像示意圖
│   └── platform-specs.svg       # tvOS、visionOS、macOS、watchOS 官方關鍵數值總覽
└── references/
    ├── platforms.md             # 各平台完整細節與 tvOS 2–9 欄規格表（按需載入）
    └── implementation.md        # SwiftUI / UIKit / AppKit / WatchKit / Unity API 與 Web CSS 對照表
```

---

### 安裝與使用方式

#### 使用 Skills CLI
```bash
npx skills add mila8584/apple-hig-layout
```

#### 手動安裝
將 `SKILL.md` 與 `references/` 複製到您的 AI Agent Skills 目錄：

- **Antigravity（全域）**：`~/.gemini/config/skills/apple-hig-layout/`
- **Claude Code（全域）**：`~/.claude/skills/apple-hig-layout/`
- **專案專屬**：`.agents/skills/apple-hig-layout/`

#### 常見用法範例
- 「幫我用 `apple-hig-layout` 規劃這個 iPad + iPhone App 的首頁與側邊欄版面結構」
- 「幫我審查這個頁面的視覺層級、Safe Area 與大字級重排有沒有違反 Apple HIG Layout」
- 「搭配 `apple-hig-layout` 與 `apple-liquid-glass` 設計一個 macOS 風格的儀表板」

---

## English

An **unofficial, independent** AI Agent Skill distilling [Apple's Human Interface Guidelines — Layout](https://developer.apple.com/design/human-interface-guidelines/layout) (verified against Apple DocC data updated 2026-09-09, supplemented with `Scroll views` and `Spatial layout`). It equips coding and design agents with a repeatable **5-step layout workflow** and an exhaustive **Layout Audit checklist** for designing screens, wireframes, responsive web apps, and native Apple apps.

> **Scope split:** This skill governs **spatial structure and adaptability** (visual hierarchy, grouping, progressive disclosure, content-vs-chrome separation, safe areas, layout guides, size classes, Dynamic Type reflow, RTL, and platform geometry). Pair with `apple-liquid-glass` when you also need Liquid Glass materials, refraction, type scales, and system colors.

### Core Principles at a Glance

1. **Content vs. Chrome & Safe Areas** — Extend backgrounds and scrollable canvases edge-to-edge beneath floating controls; use **Scroll Edge Effects** instead of opaque backing bars, **Background Extension Effects** (mirror + blur) when sidebars would occlude hero art, and keep critical content/controls inside the **Safe Area** (see [Layout Anatomy diagram](#1-內容與控制項分離--安全區域content-vs-chrome--safe-area)).
2. **Space-Driven Adaptability (Size Classes)** — Branch layouts on horizontal and vertical **Size Classes** (`Compact` / `Regular`, or CSS Container Queries on Web) rather than device idiom or orientation, preserving full functionality across all four combinations (see [Size Classes matrix](#2-以可用空間決定版面四種-size-classes-組合)).
3. **Dynamic Type Reflow & Logical RTL** — Reflow horizontal rows into vertical stacks and multi-line containers as text scales up; use logical `leading`/`trailing` bounds so RTL locales mirror cleanly (see [Dynamic Type & RTL diagram](#3-dynamic-type-動態字級重排--語系方向鏡像ltr--rtl)).
4. **Exact Official Platform Metrics** — No invented spacing grids or pixel breakpoints; includes every published numeric layout constraint across **tvOS** (60/80 pt safe area, 2–9 column grid table), **visionOS** (60 pt control spacing, inline 3D inset, adjacent windows vs. ornaments, Look to Scroll), **macOS** (bottom-edge avoidance, camera housing safe area), and **watchOS** (max 3 glyph / 2 short-text buttons per row, wrist-flip autorotation) (see [Platform Specs diagram](#4-各平台官方關鍵數值規範不捏造規則)).

### Installation

```bash
npx skills add mila8584/apple-hig-layout
```

Or copy `SKILL.md` and `references/` manually into:
- **Antigravity (Global):** `~/.gemini/config/skills/apple-hig-layout/`
- **Claude Code (Global):** `~/.claude/skills/apple-hig-layout/`
- **Project-local:** `.agents/skills/apple-hig-layout/`

## Provenance & License

Content is an independent distillation based on [Apple's Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/layout) (`Layout`, `Scroll views`, and `Spatial layout`), accompanied by original wireframe SVG diagrams. Apple, iOS, iPadOS, macOS, tvOS, visionOS, watchOS, and SwiftUI are trademarks of Apple Inc. This repository is an unofficial community agent-skill reference and is not affiliated with or endorsed by Apple Inc.

Original skill files, documentation, and SVG diagrams in this repository are released under the [MIT License](./LICENSE).
