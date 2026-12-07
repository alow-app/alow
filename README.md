<div align="center">

# Alow

**`alow` `/əˈloʊ/` — *adv. quietly, in a low voice.***

Your quiet native AI companion & multi-agent pulse hub for macOS.

*Pure Swift + Metal · ~12 MB · 0.0% idle CPU · macOS 14 Sonoma+*

[Website (`alow.app`)](https://alow.app) · [Download Latest](https://github.com/alow-app/alow/releases/latest) · [Privacy Policy](https://alow.app/privacy.html) · [Report an Issue](https://github.com/alow-app/alow/issues)

</div>

---

## What is Alow?

Most AI desktop apps wrap a 300 MB browser and pull you out of your flow. **Alow** is built purely with native Apple frameworks (**AppKit, SwiftUI, Metal**) so AI rests as a whisper-thin hairline beside your active window and rises as a 120fps monochrome fluid capsule whenever you press `⌥Space`.

### Highlights (`v1.0.0`)

- **120fps Liquid Monochrome Capsule (`⌥Space`)**: Ask from any app, drop screenshots or files, trigger `/` slash presets and `@` file mentions, swipe between model tiers with two fingers (`⌘[` / `⌘]`), follow up inline, and paste answers straight to your cursor with `⌘↵`.
- **Ambient Edge Hairline (`0.0%` Idle CPU)**: Hugs the outer edge of your active window without blocking toolbars or inspectors in Photoshop, DaVinci Resolve, or your editor; battery-aware FPS capping protects laptop runtime.
- **Bring Your Own Key (BYOK) + Local Ollama**: Native streaming support for **OpenAI-compatible APIs** (OpenAI, DeepSeek, OpenRouter, custom relays), **Anthropic Claude**, **Google Gemini**, **local Ollama**, and **Antigravity Sidecar**.
- **Multi-Agent Pulse Hub & `alow` CLI**: Observe live tool steps, completion states, and deliverable cards from **Claude Code**, **Codex CLI**, or any shell script via safe read-only hooks (automatic backups, never intercepts approval prompts) and `~/.local/bin/alow`.
- **Bilingual UI & Starter Workflow Packs**: Automatically matches your macOS language (**English / 简体中文**) with instant switching, plus 4 non-overwriting starter packs (*Indie Dev*, *Video Post*, *Visual Design*, *Creator & Writing*) and sanitized `.alowpack.json` sharing.
- **Native `alow://` Deep Links**: Strictly allowlisted URL scheme for Apple Shortcuts, Raycast, and Stream Deck.

---

## Install

### Option 1 — Direct DMG Download (Recommended)
1. Download `Alow-1.0.0-universal.dmg` from [GitHub Releases](https://github.com/alow-app/alow/releases/latest).
2. Open the DMG and drag **Alow** into `/Applications`.
3. Launch **Alow** and finish the 60-second setup wizard.

### Option 2 — Homebrew Cask
```bash
brew install --cask alow-app/alow/alow
```
*(Or download `alow.rb` from Releases and run `brew install --cask ./alow.rb`.)*

**System Requirements**: macOS 14.0 Sonoma or later · Universal Binary (Apple Silicon M1–M4 & Intel).

---

## `alow` CLI & `alow://` Deep Links

Install the `alow` CLI in one click from **Settings → Agent Hub**:

```bash
alow status
alow pulse --title "Build finished" --state done
alow deliver ./output.mp4
```

Allowlisted deep links (prefill-only; never auto-submit paid prompts or execute shell commands):

```bash
open "alow://toggle-quickask"
open "alow://toggle-quickask?prompt=Polish+this+paragraph&tier=flash"
open "alow://toggle-rail"
open "alow://open-settings?tab=byok"
open "alow://import-pack?id=indie-dev"
open "alow://check-updates"
```

---

## Privacy & Security

- **Zero Telemetry**: No analytics SDKs, no crash uploaders, no backend proxy server.
- **Origin-Scoped Keychain Secrets**: BYOK API keys are stored strictly in local macOS Keychain bound to their normalized service origin and scrubbed from errors and diagnostics.
- **Private Local Sockets (`0700`)**: Local IPC uses user-private `0700` sockets with Darwin `getpeereid` peer-UID verification.
- **HTTPS-Only Update Checks**: Never auto-downloads or executes unsigned binaries.

Read the full [Privacy Policy](https://alow.app/privacy.html).

---

## Feedback & Support

- Found a bug or have a workflow idea? Open an [Issue](https://github.com/alow-app/alow/issues).
- Direct contact: [hi@alow.app](mailto:hi@alow.app)
