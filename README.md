<div align="center">

# Data Visualizer

**A zero-build, single-file interactive data visualization studio, spreadsheet editor, and statistical profiler that runs 100% in your browser.**

<p>
  <a href="https://datavisualize.pages.dev/"><strong>Live Demo</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/akshdeepsingh7/data-visualizer"><strong>GitHub Repo</strong></a>
  &nbsp;·&nbsp;
  <a href="#quick-start"><strong>Quick Start</strong></a>
  &nbsp;·&nbsp;
  <a href="#features"><strong>Features</strong></a>
</p>

![Live Demo](https://img.shields.io/badge/demo-live-10b981?style=for-the-badge)
![Zero Build](https://img.shields.io/badge/build-zero--build-111111?style=for-the-badge)
![Single File](https://img.shields.io/badge/single--file-index.html-4f46e5?style=for-the-badge)
![Chart.js](https://img.shields.io/badge/Chart.js-4.4.1-ff6384?style=for-the-badge)
![Privacy](https://img.shields.io/badge/privacy-100%25%20local-0ea5e9?style=for-the-badge)

</div>

---

## Table of Contents

- [Why Data Visualizer?](#why-data-visualizer)
- [How It Works](#how-it-works)
- [Features](#features)
  - [Chart Studio](#1-chart-studio)
  - [Live Spreadsheet Editor](#2-live-spreadsheet-editor)
  - [Statistical Profiler](#3-statistical-profiler)
  - [Data Input, Presets & Exports](#4-data-input-presets--exports)
- [Chart Types & Palettes](#chart-types--palettes)
- [Quick Start](#quick-start)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)

---

## Why Data Visualizer?

- **Zero Setup, Zero Backend**: Everything lives in a single [`index.html`](index.html) file. No `node_modules`, no build step, and no server required.
- **Private by Design**: Your CSV, TSV, and JSON files never leave your device — all parsing, aggregation, and rendering happen in browser memory.
- **Three Synchronized Views**: Switch seamlessly between **Chart**, **Table**, and **Stats**. Edit a cell in the table or paste raw CSV/JSON and watch the charts and statistics update immediately.
- **Publication-Ready Exports**: Download crisp **2× HiDPI PNGs** (solid or transparent) with your title and subtitle baked in, copy charts straight to the clipboard, or export cleaned CSV/JSON.

---

## How It Works

```mermaid
flowchart LR
    A["CSV / TSV / JSON\n(Drag & Drop, Paste, or Blank Table)"] --> B["Live Parser & State\n(PapaParse + 30-step Undo)"]
    B --> C["Chart View\n8 Chart Types + KPIs"]
    B --> D["Table View\nInline Edit, Filter & Sort"]
    B --> E["Stats View\nNumeric & Categorical Profiler"]
    C --> F["Export\nPNG 2× · Transparent PNG · Clipboard · CSV · JSON"]
```

---

## Features

### 1. Chart Studio
- **KPI Summary Strip**: A 4-card metric overview above the canvas that automatically adapts to your active series.
- **Flexible Data Mapping**:
  - Choose any column for **X-Axis / Labels**.
  - Toggle single or multi-series **Y-Axis / Values** chips.
  - Apply **Aggregation** (`Raw`, `Sum`, `Average`, `Count`) and **Sorting** (`Original`, `Value ↓`, `Value ↑`, `Label A–Z`).
- **Customization & Styling**:
  - Custom **Chart Title** and **Subtitle**.
  - **Number Formats**: `Auto`, `Currency ($)`, `Percent (%)`, and `Compact (1.2K)` (with smart year-column detection).
  - Toggle **Stacked series**, **Smooth curves**, **Data labels**, **Average line**, **Gridlines**, and **Legend position** (`Top`, `Bottom`, `Hidden`).
  - **Light & Dark Mode** toggle that styles the UI, chart axes, tooltips, and exported images.

### 2. Live Spreadsheet Editor
- **Inline Editing**: Click any cell to edit values or click any column header to rename it.
- **Table Operations**: Add or delete rows and columns, filter rows via live search, and sort ascending/descending by any column.
- **30-Step Undo History**: Revert mistakes with the **Undo** button or `⌘Z` / `Ctrl+Z`.
- **Two-Way Sync**: Every table edit automatically updates the Raw CSV/JSON editor, Chart view, and Stats view.

### 3. Statistical Profiler
- **Dataset Metadata Strip**: Displays Total Rows, Total Columns, Numeric Columns, and Categorical Columns at a glance.
- **Numeric Column Summary**: Computes `Valid`, `Missing`, `Sum`, `Mean`, `Median`, `Min`, `Max`, `Std Dev`, and a visual **Min–Max Range** indicator bar.
- **Categorical Column Summary**: Computes `Valid`, `Missing`, `Unique` count, and the **Most Frequent** value.

### 4. Data Input, Presets & Exports
- **Global Drag & Drop**: Drop `.csv`, `.tsv`, `.json`, or `.txt` files anywhere on the browser window.
- **Live Raw Editor**: Paste raw CSV, TSV, or JSON arrays with 300ms debounced parsing and a live sync status indicator.
- **Start from Scratch**: Create a blank editable table or clear all data in one click.
- **4 Built-In Sample Datasets**:

  | Preset | Columns | Default View |
  | :--- | :--- | :--- |
  | **Company Financials** | `Year, Revenue, Expenses, Profit` | Bar · Currency |
  | **SaaS Monthly Growth** | `Month, MRR, New Users, Churn Rate` | Area · Auto |
  | **Product Category Sales** | `Category, Q1, Q2, Q3, Q4` | Bar · Compact |
  | **City Climate Comparison** | `City, Avg Temp °C, Rainfall mm, Sunshine hrs` | Radar · Auto |

- **Export Options**:
  - **Download PNG (2×)** — High-resolution composite image with title & subtitle
  - **PNG (Transparent)** — Transparent background for presentations and docs
  - **Copy Chart Image** — One-click clipboard copy (falls back to PNG download if clipboard access is blocked)
  - **Export CSV** / **Export JSON** — Download your edited dataset

---

## Chart Types & Palettes

### Supported Chart Types

| Chart Type | Series Support | Best For |
| :--- | :--- | :--- |
| **Bar** | Multi-series | Comparing values across categories |
| **H-Bar** | Multi-series | Long category labels & rankings |
| **Line** | Multi-series | Trends over time |
| **Area** | Multi-series | Cumulative or volume trends |
| **Doughnut** | Single-series | Proportions with a clean center |
| **Pie** | Single-series | Part-to-whole breakdowns |
| **Scatter** | Single-series | Numeric X/Y correlation |
| **Radar** | Multi-series | Multi-metric comparisons |

### Curated Color Palettes

| Palette | Hex Swatches |
| :--- | :--- |
| **Monochrome Ink** | `#111111` `#525252` `#737373` `#a3a3a3` `#d4d4d4` `#404040` |
| **Indigo Slate** *(Default)* | `#4f46e5` `#64748b` `#0ea5e9` `#6366f1` `#94a3b8` `#334155` |
| **Nordic Earth** | `#0f766e` `#b45309` `#4d7c0f` `#3b82f6` `#78350f` `#64748b` |
| **Editorial Vivid** | `#2563eb` `#e11d48` `#10b981` `#f59e0b` `#8b5cf6` `#06b6d4` |
| **Emerald Sage** | `#059669` `#34d399` `#065f46` `#6ee7b7` `#047857` `#a7f3d0` |

---

## Quick Start

### Use Online
Open **[datavisualize.pages.dev](https://datavisualize.pages.dev/)** in any modern browser — no sign-up or installation required.

### Run Locally
```bash
git clone https://github.com/akshdeepsingh7/data-visualizer.git
cd data-visualizer
```

- **Open directly**: Double-click [`index.html`](index.html) in your file explorer.
- **Or serve locally**:
  ```bash
  # Python
  python -m http.server 8080

  # Node.js
  npx serve .
  ```
  Then open `http://localhost:8080`.

### Deploy Anywhere
Because there is no build step, you can deploy the repository root directly to **Cloudflare Pages**, **GitHub Pages**, **Vercel**, or **Netlify** with zero configuration.

> **Note:** CDN libraries (Tailwind CSS, Chart.js, PapaParse, and Google Fonts) require an internet connection on load.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `⌘B` / `Ctrl + B` | Toggle sidebar |
| `⌘Z` / `Ctrl + Z` | Undo last table or data edit *(outside text inputs)* |
| `Enter` | Move focus down to the next row in the same column *(Table view)* |
| `Tab` | Move focus to the next cell *(Table view)* |

---

## Tech Stack

- **Core**: Vanilla HTML5, CSS3, ES6+ JavaScript
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) (Play CDN with class-based dark mode)
- **Charting**: [Chart.js 4.4.1](https://www.chartjs.org/) + custom canvas plugins (`prismDataLabelsPlugin`, `prismAverageLinePlugin`)
- **Parsing**: [PapaParse 5.3.2](https://www.papaparse.com/) (CSV / TSV parsing & unparsing)
- **Typography**: [Inter](https://rsms.me/inter/) & [JetBrains Mono](https://www.jetbrains.com/lp/mono/)

---

## Project Structure

```text
data-visualizer/
├── index.html    # Self-contained app (UI, styles, state, charts, table, stats, exports)
└── README.md     # Documentation
```

---

<div align="center">
  Built with zero build tools · <a href="https://datavisualize.pages.dev/">Try it live</a>
</div>
