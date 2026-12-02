<p align="center">
  <img src="assets/readme-banner.webp" alt="Ink To Card: map handwriting colors to mind-map card colors, with automatic tracking and batch processing" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="Noncommercial License" src="https://img.shields.io/badge/license-Noncommercial-285dc5?style=flat-square"></a>
  <a href="https://github.com/642827083/Ink-To-Card/releases/latest"><img alt="Release 1.0.9" src="https://img.shields.io/badge/release-v1.0.9-285dc5?style=flat-square"></a>
  <img alt="MarginNote 4.2.3+" src="https://img.shields.io/badge/MarginNote-4.2.3%2B-142344?style=flat-square">
  <img alt="macOS | iPadOS" src="https://img.shields.io/badge/platform-macOS%20%7C%20iPadOS-1d2a4a?style=flat-square">
</p>

<p align="center"><a href="README.md">简体中文</a> · <b>English</b></p>

<h1 align="center">Ink To Card</h1>

**Ink To Card** is a classic MarginNote extension that reads the regular pen colors in each card's latest handwritten drawing and applies a card color from the study set's mapping. Use pen colors to mark mistakes, completion, or review priorities. Recognition runs locally.

## ✨ Features

| Feature | What it does |
| --- | --- |
| **Color cards from pen strokes** | Trigger on red ink, the dominant color, or a color priority list. Black, white, and gray ink can use a separate achromatic mapping when enough ink is visible. |
| **Per-study-set mappings** | Assign card colors 1–16 or capture the color of an existing card. Mappings start disabled. |
| **Automatic tracking** | Follow a single selected card. Once a drawing has been saved and its state has stabilized, the extension applies your color rule. Double-click the extension icon to toggle tracking. |
| **Batch processing** | Process selected cards, their immediate children, or all descendants. Descendant scopes exclude the selected cards and merge overlaps. You can stop a batch and undo completed changes one card at a time. |
| **Drawing diagnostics** | Inspect the drawing comment and regular pen strokes used for recognition. Export a drawing sample manually to investigate an unsupported format. |

## 🚀 Installation and use

1. Use **MarginNote 4.2.3 or later** and enable **Allow uncertified extensions** in the extension settings.
2. Download the latest **.mnaddon** from [GitHub Releases](https://github.com/642827083/Ink-To-Card/releases/latest), open it in MarginNote, and follow the prompts.
3. Open a study set, select a card with a handwritten drawing, then open the extension panel.

## 🧭 Quick reference

| To do this | Use these controls |
| --- | --- |
| **Mark a mistake with red ink** | Assign a card color to red in **Color Mapping**, then use the red-ink rule. The red strokes need to reach the minimum visible ink threshold. |
| **Mark a status with black or gray ink** | Set a card color for **Achromatic Ink**. It applies when enough regular pen ink is visible and there is no chromatic ink. |
| **Process the current card** | Choose **Analyze and Recolor Now**. When automatic tracking is enabled, it continues after the panel closes. |
| **Process a group of cards** | Open **Batch Processing** and choose the selected cards, immediate children, or all descendants. |
| **Investigate a skipped card** | Use **Check Handwriting Source**. You can export a sample manually and decide whether to share it with the community. |

## 🔒 Data and compatibility

- Recognition runs on your device and requires no AI, API key, or MN Utils. A manually exported JSON sample contains the full drawing data. Review it before sharing.
- Recognition uses the last saved handwritten drawing on the card. It excludes image attachments, document-canvas strokes, and independent mind-map drafts. Marker-only drawings, missing media, and unsupported formats leave the card color in place.
- Recognition estimates the visible area of regular pen strokes. The displayed card color depends on the study set palette and card style.

## 🛠 Development

```bash
npm ci
npm run check
npm test
npm run build
npm run build:release
```

The development build creates `Ink To Card Test.mnaddon`. A release build rejects version `0.0.0` and stops if the installer already exists. See the [focus and handwriting API notes](docs/focus-and-handwriting-api.md) for host capabilities. Handwriting changes still require verification in MarginNote on a device.

## 💬 Help and feedback

Share feedback in the [MarginNote Chinese community thread](https://bbs.marginnote.com.cn/t/topic/68658/).

## 🙏 Acknowledgments

- [mn-docs](https://mn-docs.museday.top), the community-maintained MarginNote extension API documentation.
- The MarginNote team and the [MarginNote Chinese community](https://bbs.marginnote.com.cn).

## 📄 License

[Noncommercial License](LICENSE) © 2026 [Joe233333](https://github.com/642827083).
