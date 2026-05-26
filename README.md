# 🎨 MiMoExcalidraw

### Collaborative Whiteboard — Powered by Xiaomi MiMo V2.5

A fully client-side whiteboard drawing tool with freehand drawing, shapes, text, color picker, and export. Draw diagrams, sketch ideas, annotate screenshots — all in your browser with zero accounts and zero dependencies.

[![Live Demo](https://img.shields.io/badge/Live-Demo-000?style=for-the-badge&logo=github)](https://gyoomei.github.io/mimoexcalidraw/)
[![Try Now](https://img.shields.io/badge/Try-Now-89b4fa?style=for-the-badge&logo=googlechrome)](https://gyoomei.github.io/mimoexcalidraw/)
[![AI](https://img.shields.io/badge/AI-Xiaomi%20MiMo%20V2.5-f97316?style=for-the-badge)](https://mimo.xiaomi.com/)
[![Zero API](https://img.shields.io/badge/Zero-API-22c55e?style=for-the-badge)](#)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

---

## 📖 The Problem

Online whiteboard tools (Excalidraw, Miro, FigJam) require accounts, internet, and are heavyweight for quick sketching. There's no instant, privacy-first whiteboard that opens in any browser — just draw and export.

## ✨ How it works

```
You pick:     Tool (pencil, line, rect, circle, arrow, text, eraser)
You draw:     Click and drag on canvas
You style:    Color palette + stroke size
You export:   PNG or SVG
```

**That's the entire UX** — open, draw, export. No accounts, no install, no internet needed.

## 🎯 Core Features

| Capability | Detail |
|---|---|
| Drawing Tools | Pencil, Line, Rectangle, Circle, Arrow, Text, Eraser, Select |
| Colors | 16-color palette (Catppuccin theme) |
| Stroke Size | 6 sizes: 1, 2, 3, 5, 8, 12px |
| Undo/Redo | Full history with Ctrl+Z / Ctrl+Y |
| Export PNG | Raster export at canvas resolution |
| Export SVG | Vector export with all shapes as SVG elements |
| Keyboard Shortcuts | P/L/R/C/A/T/E/S for tools, Ctrl+Z/Y undo/redo |
| Touch Support | Full touch drawing for tablets and phones |
| Dark/Light Theme | Toggle with persistence |
| Grid Dots | Subtle dot grid for alignment |

## 🏗️ Architecture

```
┌──────────────────────────────────────┐
│  Canvas 2D ── Element Array          │
│       │                               │
│  Draw ──── path/line/rect/circle/    │
│            arrow/text/eraser          │
│       │                               │
│  Store ─── elements[] per session     │
│  Undo ──── undoStack/redoStack        │
│  Export ── PNG (canvas.toDataURL)     │
│            SVG (manual SVG string)    │
└──────────────────────────────────────┘
```

## 💡 Architecture Decisions

**Why Canvas 2D over SVG for rendering?** Canvas gives pixel-perfect freehand drawing with natural stroke rendering. SVG is generated on export for vector quality. Best of both worlds: smooth drawing experience + scalable export.

**Why Catppuccin colors?** A curated 16-color palette that works on both dark and light backgrounds. Each color has enough contrast to be visible on any surface, and the palette covers warm, cool, neutral, and accent tones.

**Why single HTML?** Whiteboard tools are used for quick capture — the faster you can start drawing, the better. Single file opens instantly from any file manager, no server setup needed.

## 🧪 Try these examples

| Action | Result |
|---|---|
| Pencil + draw a circle | Smooth freehand stroke |
| Rectangle + drag | Outlined rectangle shape |
| Arrow + drag | Line with arrowhead |
| Text + click + type | Text at click position |
| Eraser + draw over | Erases by drawing in canvas background color |
| Export SVG | Scalable vector file for print |

## 🛠️ Stack

- **Frontend:** Vanilla JavaScript, single HTML file (~22KB)
- **Canvas:** HTML5 Canvas 2D with manual element rendering
- **Colors:** [Catppuccin](https://catppuccin.com/) palette (16 colors)
- **Fonts:** [Space Grotesk](https://fonts.google.com/specimen/Space+Grotesk) + [Outfit](https://fonts.google.com/specimen/Outfit) + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono)
- **Hosting:** GitHub Pages (zero infra cost)

## 🚀 Quick Start

```bash
git clone https://github.com/gyoomei/mimoexcalidraw.git
open mimoexcalidraw/index.html
# or
python3 -m http.server 8080 -d mimoexcalidraw
```

## 📄 License

MIT — free for personal and commercial use.

**Built with 🧠 [Xiaomi MiMo V2.5](https://mimo.xiaomi.com/) · Submitted to [MiMo 100T program](https://mimo.xiaomi.com/)**
