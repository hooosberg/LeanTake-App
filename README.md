# LeanTake (恰录) — 4.2 MB Native macOS Screen Recorder & Free Virtual Camera

> **Official Website:** [leantake.hooosberg.com](https://leantake.hooosberg.com/) · **Direct Notarized DMG:** [Download v2.3.2 (4.2 MB)](https://leantake.hooosberg.com/downloads/leantake/LeanTake.dmg) · **Product Hunt:** [#12 Product of the Day](https://www.producthunt.com/products/leantake)

[English](README.md) · [简体中文](docs/README.zh-CN.md) · [繁體中文](docs/README.zh-Hant.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md) · [Deutsch](docs/README.de.md) · [Français](docs/README.fr.md) · [Español](docs/README.es.md) · [Italiano](docs/README.it.md) · [Português](docs/README.pt-BR.md) · [Русский](docs/README.ru.md) · [العربية](docs/README.ar.md)

---

**LeanTake** is a **4.2 MB** native Swift macOS screen recorder and virtual camera built directly on Apple's **ScreenCaptureKit** and **CoreMediaIO (CMIO)**.

Stronger than macOS built-in recording (`⌘⇧5`), and drastically lighter than Electron or heavy studio suites:
- **Zero Export Wait:** Hardware-encoded `.mov` recordings stream directly to disk and are ready in Finder the instant you click **Stop**.
- **Free Online Meeting & Live Streaming Mode (`LeanTake Camera`):** Unlimited streaming with **0 disk usage** to Zoom, Google Meet, Microsoft Teams, OBS Studio, Tencent Meeting, Feishu/Lark, DingTalk, Slack, and Discord.
- **System-Level Invisible Tools:** Floating control bar and **Invisible Teleprompter** are excluded at the macOS window level—you see your script, viewers only see your presentation.
- **100% Local & Privacy-First:** No login, no cloud uploads, no tracking.

<p align="center">
  <img src="assets/hero.jpg" alt="LeanTake macOS screen recorder floating toolbar and 3D calico cat paw cursor" width="840" />
</p>

---

## Key Features

| Feature | Included in Free ($0 Forever) | Pro Lifetime ($14.99 Early Bird / Reg. $24.99) |
|---|---|---|
| **Recording Duration & Watermark** | Unlimited, zero watermark | Unlimited, zero watermark |
| **Virtual Camera (`LeanTake Camera`)** | Unlimited live streaming (0 disk) | Streaming + parallel local HD `.mov` backup |
| **Resolution & Frame Rate** | 720p / 1080p at 24 / 30 fps | Higher resolutions, 60 fps, custom bitrate |
| **3D Cursors** | Cotton Glove cursor | All **9 3D Cat Paw & Glove cursors** + System / Hidden |
| **Screen Pen & Tablet Pressure** | Pencil (12 colors, stroke width) | Pencil + Line, Arrow, Rectangle, Circle, Eraser |
| **Magnifier** | Live region & cursor zoom | Live region & cursor zoom |
| **Invisible Teleprompter** | — | Built-in stealth teleprompter (recordings & live calls) |
| **Camera & Layout** | Circular picture-in-picture | Separate camera track + Side 1/3 soft-gradient portrait |
| **Crash Recovery & Power Saving** | Auto 2s journal + Eco/Deep Sleep | Auto 2s journal + Eco/Deep Sleep |
| **Devices & License** | No activation required | Up to **3 personal Macs** (offline Ed25519, 14-day refund) |

<p align="center">
  <img src="assets/pen-magnifier.jpg" alt="LeanTake real-time arrow pen, magnifier zoom, and 3D cat paw cursor" width="415" />
  <img src="assets/meeting-mode.jpg" alt="LeanTake Camera virtual camera running live in meetings with side 1/3 gradient portrait" width="415" />
</p>

---

## Comparison: LeanTake vs. Alternatives

| Dimension | macOS Built-in (`⌘⇧5`) | Heavy Studio Suites / Electron Recorders | **LeanTake (Native Swift)** |
|---|---|---|---|
| **App Bundle Size** | System built-in | 200 MB – 600+ MB | **4.2 MB native Swift** |
| **Wait Time After Stop** | Quick, basic capture | Minutes of timeline/export rendering | **0 sec — `.mov` ready immediately** |
| **Live Annotations & Zoom** | None | Post-production only | **Real-time Pen, Arrows, Magnifier & Tablet Pressure** |
| **Invisible Teleprompter** | None | Rarely built-in or visible on capture | **System-level stealth window (hidden from video & calls)** |
| **Virtual Camera for Meetings** | None | Heavy CPU / separate plugins required | **Free native CMIO `LeanTake Camera` (0 disk)** |
| **Pricing Model** | Free | $99–$229 or recurring subscriptions | **Forever Free core · $14.99 Early Bird one-time Pro** |

---

## Download & Verification (v2.3.2 · Build 49)

- **System Requirements:** macOS 15.0+ (Apple Silicon M1/M2/M3/M4)
- **Official Site Download:** [https://leantake.hooosberg.com/downloads/leantake/LeanTake.dmg](https://leantake.hooosberg.com/downloads/leantake/LeanTake.dmg)
- **GitHub Release Mirror:** [Releases v2.3.2](https://github.com/hooosberg/LeanTake-App/releases/latest)
- **Signing & Notarization:** Signed with Apple Developer ID (`Yuanbo Hu`, Team `STWPBZG6S7`) and notarized + stapled by Apple
- **SHA-256 (`LeanTake-2.3.2.dmg` / `4,471,072` bytes):**
  ```text
  a98745f478cebcbfc5ce98cf37119d9e80ebd0674c239af2bd981c0dd00573a6
  ```

---

## Quick Links

- **Official Website & Demo:** [https://leantake.hooosberg.com/](https://leantake.hooosberg.com/)
- **Pricing & One-Time License ($14.99):** [https://leantake.hooosberg.com/pricing](https://leantake.hooosberg.com/pricing)
- **Lost Your License Key? Recover by Email:** [https://leantake.hooosberg.com/pricing#recover](https://leantake.hooosberg.com/pricing#recover)
- **User Guide & Virtual Camera Setup:** [https://leantake.hooosberg.com/guide](https://leantake.hooosberg.com/guide)
- **Support & Feedback:** [GitHub Issues](https://github.com/hooosberg/LeanTake-App/issues) or `support@hooosberg.com`

---

## About This Repository

This public repository serves as the **official multilingual documentation hub, issue tracker, and public notarized release mirror** for **LeanTake**. LeanTake is proprietary commercial software developed in native Swift by Yuanbo Hu (`hooosberg`); its core application source code is maintained privately.
