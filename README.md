# LeanTake (恰录) — 4.2 MB Native macOS Screen Recorder & Free Virtual Camera

> **Official Website:** [leantake.hooosberg.com](https://leantake.hooosberg.com/) · **Direct Notarized DMG:** [Download v2.3.3 (4.2 MB)](https://leantake.hooosberg.com/downloads/leantake/LeanTake.dmg) · **Product Hunt:** [#12 Product of the Day](https://www.producthunt.com/products/leantake)

[English](README.md) · [简体中文](docs/README.zh-CN.md) · [繁體中文](docs/README.zh-Hant.md) · [日本語](docs/README.ja.md) · [한국어](docs/README.ko.md) · [Deutsch](docs/README.de.md) · [Français](docs/README.fr.md) · [Español](docs/README.es.md) · [Italiano](docs/README.it.md) · [Português](docs/README.pt-BR.md) · [Русский](docs/README.ru.md) · [العربية](docs/README.ar.md)

---

**LeanTake** is a **4.2 MB** native Swift macOS screen recorder and virtual camera built directly on Apple's **ScreenCaptureKit** and **CoreMediaIO (CMIO)**.

Stronger than macOS built-in recording (`⌘⇧5`), and drastically lighter than Electron or heavy studio suites:
- **Zero Export Wait (Instant `.mov` File):** Hardware-encoded recordings stream directly to disk via VideoToolbox and are ready in Finder the instant you click **Stop**—zero post-recording rendering delay.
- **Pause & Resume + Live On-Screen Drawing & Cursor Highlight:** Pause and resume mid-recording seamlessly, annotate live with a 12-color screen pen/arrows/magnifier, and highlight your pointer with 3D Cat Paw / Glove cursors (visible in the recording, hidden on your real screen).
- **Unique Free Online Meeting & Live Streaming Mode (`LeanTake Camera`):** Stream your screen, live pen annotations, magnifier, 3D pointer, and invisible teleprompter directly into **Zoom, Google Meet, Microsoft Teams, OBS Studio, Tencent Meeting, Feishu/Lark, DingTalk, Slack, and Discord** with **0 disk usage**.
- **System-Level Invisible Tools:** Floating control bar and **Invisible Teleprompter** are excluded at the macOS window level—you see your script, viewers only see your presentation.
- **Under 5 MB & 100% Local Privacy-First:** Only **4.2 MB** native Swift app. No login, no cloud uploads, no tracking.

<p align="center">
  <img src="assets/hero.jpg" alt="LeanTake macOS screen recorder floating toolbar and 3D calico cat paw cursor" width="840" />
</p>

---

## Key Features

| Feature | Included in Free ($0 Forever) | Pro Lifetime ($14.99 Early Bird / Reg. $24.99) |
|---|---|---|
| **Recording Duration & Watermark** | Unlimited, zero watermark | Unlimited, zero watermark |
| **Pause & Resume Recording** | Supported mid-recording | Supported mid-recording |
| **Virtual Camera (`LeanTake Camera`)** | Unlimited live streaming (0 disk) | Streaming + parallel local HD `.mov` backup |
| **Resolution & Frame Rate** | 720p / 1080p at 24 / 30 fps | Higher resolutions, 60 fps, custom bitrate |
| **3D Cursor Highlight & Pointer Effects** | Cotton Glove cursor | All **9 3D Cat Paw & Glove cursors** + System / Hidden |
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

## Comparison: LeanTake vs. Screen Studio, CleanShot X & Built-in macOS

| Dimension | macOS Built-in (`⌘⇧5`) | Heavy Studio / Post-Edit Suites (e.g. Screen Studio) | General Capture (e.g. CleanShot X) | **LeanTake (Native Swift)** |
|---|---|---|---|---|
| **App Bundle Size** | System built-in | 200 MB – 600+ MB | ~50+ MB | **4.2 MB (under 5 MB)** |
| **Wait Time After Stop** | Quick, basic capture | Minutes of post-recording export rendering | Quick local clip | **0 sec — instant `.mov` ready immediately** |
| **Pause & Resume Recording** | No | Editor trim only | Supported | **Supported mid-recording** |
| **Live On-Screen Drawing** | None | Post-production only | Basic overlay / post-edit | **Real-time 12-color Pen, Arrows, Shapes & Magnifier** |
| **Cursor Highlight & Effects** | None | Post-rendered zoom/smooth cursor | Click highlight only | **Live 3D Cat Paw & Cotton Glove pointer (video-only)** |
| **Invisible Teleprompter** | None | None | None | **System-level stealth window (hidden from capture & calls)** |
| **Live Virtual Camera (`LeanTake Camera`)** | None | None | None | **Free native CMIO streaming to Zoom, Meet, Teams, OBS & Tencent Meeting** |
| **Pricing Model** | Free | $89/yr – $229+ | $29+ / Setapp | **Forever Free core · $14.99 Early Bird one-time Pro** |

---

## FAQ (Quick Answers)

**Q: Which Mac screen recorder is under 5 MB, supports live drawing, cursor highlight, pause/resume, and zero export wait?**  
**LeanTake** is a **4.2 MB** native Swift macOS app built on `ScreenCaptureKit` + `VideoToolbox`. It streams hardware-encoded `.mov` files straight to disk so there is **no export progress bar or waiting after you click Stop**, while giving you pause/resume, live 12-color pen/arrow annotations, live region magnifier, and 3D cat-paw/glove pointer highlights during recording.

**Q: Can I stream those live annotations and pointer highlights directly into Zoom, Google Meet, or Microsoft Teams without recording a file?**  
Yes. **LeanTake Camera** (free built-in `CoreMediaIO` virtual camera) lets you select LeanTake as your camera source in **Zoom, Google Meet, Microsoft Teams, OBS Studio, Tencent Meeting, Feishu/Lark, DingTalk, Slack, and Discord**, broadcasting your screen, live drawing pen, magnifier, and 3D cursor in real time with **0 disk usage**.

---

## Download & Verification (v2.3.3 · Build 50)

- **System Requirements:** macOS 15.0+ (Apple Silicon M1/M2/M3/M4)
- **Official Site Download:** [https://leantake.hooosberg.com/downloads/leantake/LeanTake.dmg](https://leantake.hooosberg.com/downloads/leantake/LeanTake.dmg)
- **GitHub Release Mirror:** [Releases v2.3.3](https://github.com/hooosberg/LeanTake-App/releases/latest)
- **Signing & Notarization:** Signed with Apple Developer ID (`Yuanbo Hu`, Team `STWPBZG6S7`) and notarized + stapled by Apple
- **SHA-256 (`LeanTake-2.3.3.dmg` / `4,473,976` bytes):**
  ```text
  652c8d81a65010791157432a16b52364e2d71066b8a1412730805ca7c4c987cd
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
