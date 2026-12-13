# Roomy: Wide AI Chats

<p align="center">
  <strong>Widen ChatGPT and Gemini chats, control table widths, and inspect structured data with zero friction.</strong>
</p>

<p align="center">
  <a href="https://github.com/aajli-Abdallah/roomy/releases/tag/v3.0.8"><img src="https://img.shields.io/badge/Release-v3.0.8-blue.svg" alt="Release v3.0.8" /></a>
  <img src="https://img.shields.io/badge/Platform-Chrome%20%7C%20Edge%20%7C%20Brave-success.svg" alt="Platform" />
  <img src="https://img.shields.io/badge/Manifest-MV3-orange.svg" alt="Manifest V3" />
  <img src="https://img.shields.io/badge/Privacy-100%25%20Offline%20%7C%20Zero%20Telemetry-green.svg" alt="Privacy" />
  <img src="https://img.shields.io/badge/License-Copyright%20%C2%A9%202026%20AAJLI%20Abdallah-lightgrey.svg" alt="License" />
</p>

---

## 💡 Value Proposition & Pitch

AI chat interfaces like **ChatGPT** and **Gemini** artificially constrict messages into narrow reading columns and clamp tables inside miniature scroll boxes. When an answer outputs a wide comparison table, text wraps onto 10+ lines or forces a horizontal slider even when the browser has ample unused screen width.

**Roomy** eliminates these artificial constraints. It gives you full control over conversation width, auto-fits narrow table containers, allows in-page table stretching and text un-wrapping, and provides one-click export (CSV, Excel, Markdown) and full-screen inspection. 100% client-side, zero analytics, zero external network requests.

---

## 📖 Table of Contents

- [💡 Highlights & Principles](#-highlights--principles)
- [🎯 Key Features](#-key-features)
- [🎨 Design & User Experience](#-design--user-experience)
- [🔒 Privacy & Offline First](#-privacy--offline-first)
- [🏗️ Technical Architecture](#-technical-architecture)
- [📥 Installation](#-installation)
- [📦 Changelog & Releases](#-changelog--releases)
- [👤 Author](#-author)

---

## 💡 Highlights & Principles

- **100% Offline & Private**: Zero external API calls, zero analytics or telemetry, no background network traffic.
- **Dynamic Adaptability**: Works across ChatGPT (`chatgpt.com`, `chat.openai.com`) and Gemini (`gemini.google.com`) with dedicated per-site styling and layout engines.
- **In-Page Table Dominance**: Auto-expands cramped table wrappers, eliminates unnecessary sliders, and provides on-demand in-page stretching.
- **Zero-Dependency & Non-Destructive**: Safe DOM mutations compatible with Gemini's Trusted Types and ChatGPT's React lifecycle.

---

## 🎯 Key Features

### 🖥️ Conversation Width Management
- **Presets**: Normal, Wide (1300px), Extra wide (1800px), and Full width (100%).
- **Custom Slider**: Fine-tune conversation width between 600px and 2400px.
- **Keyboard Shortcut**: `Alt+Shift+W` instantly cycles width modes on the active tab with visual toast confirmation.
- **Synced Width**: The input/prompt box automatically expands to match the conversation column.

### 📊 In-Page & Expanded Table Superpowers
- **Auto-Fit & Slider Elimination (v3.0.8)**: Automatically stretches narrow wrapper containers (`.table-container`, `div:has(> table)`) so tables fit the full conversation width without premature horizontal scrollbars.
- **↔ Stretch**: Toggle individual in-page tables to 100% full width directly from the hover toolbar.
- **⇄ No wrap**: Stop cell text from breaking into dozens of vertical lines; preserves clean horizontal rows with scroll.
- **⤢ Expand View**: Full-screen modal with sticky headers, sticky first column, row counts, and site icon toggles.
- **Instant Export**: Copy any table directly to **CSV**, **Excel** (tab-delimited, perfect for Google Sheets and Excel), or formatted **Markdown**.

### 💻 Code Blocks & Spacing
- **Wrap Long Code**: Prevent horizontal scrollbars inside `pre` / `code` blocks on demand.
- **Extra Table Spacing**: Clean cell padding and vertical spacing separating tables from text paragraphs.

---

## 🎨 Design & User Experience

- **Floating Ergonomic Toolbar**: Appears smoothly when hovering over any conversation table without interfering with streaming responses.
- **Dark & Light Mode Harmony**: Automatically matches the host page's color scheme and contrast.
- **Status Indicator**: Real-time readout in the popup displaying active width and hook status.

---

## 🔒 Privacy & Offline First

Roomy operates entirely inside your local browser instance:
- **0 Network Requests**: All scripts, styles, and SVGs are local.
- **0 Telemetry / Tracking**: No usage stats, cookies, or remote pings.
- **Safe Persistence**: Settings are saved locally via `chrome.storage.sync` and cached in `localStorage` to eliminate layout flashes on initial render.

---

## 🏗️ Technical Architecture

- **Manifest**: Manifest V3 (MV3) with Service Worker background script.
- **Styling Architecture**: Scoped site-level CSS (`chatgpt.css`, `gemini.css`, `common.css`) combined with runtime layout measurement to withstand host redesigns.
- **Security**: Trusted Types compliant DOM creation; strict sanitization on cloned table overlays.

---

## 📥 Installation

1. Download or clone this repository.
2. Open Chrome, Edge, or Brave and navigate to `chrome://extensions`.
3. Enable **Developer mode** (top right toggle).
4. Click **Load unpacked** and select the `roomy` directory.
5. Reload any active ChatGPT or Gemini tabs.

---

## 📦 Changelog & Releases

See the latest updates on [GitHub Releases](https://github.com/aajli-Abdallah/roomy/releases).

- **v3.0.8**:
  - **Auto-fit & stretch table containers**: Solved Gemini and ChatGPT's narrow inner div wrappers that produced unwanted horizontal sliders despite available screen space.
  - **In-page "↔ Stretch" button**: Hover toolbar button to stretch any table across the wide container.
  - **In-page "⇄ No wrap" button**: Keep cell text on single clean lines to prevent tall, messy multi-line rows.
  - **Popup toggle**: Added *Auto-fit & stretch in-page tables* setting (enabled by default).
- **v3.0.7**:
  - Expand view: Capped site logos/favicons in links to text height; new *Site icons* toggle; stripped icon ligatures from clipboard exports.
- **v3.0.6**:
  - Extra table spacing option for enhanced cell padding and block margins.
- **v3.0.5**:
  - Unified ChatGPT Wide View and Gemini-resizer into Roomy with per-site adapter architecture.

---

## 👤 Author

**AAJLI Abdallah**  
- 📧 Email: [ingenieur.aajli@gmail.com](mailto:ingenieur.aajli@gmail.com)  
- 🐙 GitHub: [@aajli-Abdallah](https://github.com/aajli-Abdallah)  
- 🌐 Website: [aajli.com](https://aajli.com)  

© 2026 AAJLI Abdallah. All rights reserved.
