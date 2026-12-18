# Kağan Güngör

**Systems & Desktop Engineer · Rust, .NET 9 & Win32 · Local AI & Native Windows UX**

I build native, zero-telemetry Windows software that pairs deep OS integration (Win32, DWM, COM, Core Audio) with responsive UI architecture and on-device AI. Focused on deterministic reliability, fail-closed security, and low-latency desktop experiences.

<p>
  <a href="https://kagangungor.com"><img src="https://img.shields.io/badge/Website-kagangungor.com-181717?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" /></a>
  <a href="https://linkedin.com/in/kagangungor208"><img src="https://img.shields.io/badge/LinkedIn-Kağan_Güngör-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/kaganismy"><img src="https://img.shields.io/badge/X-@kaganismy-000000?style=flat-square&logo=x&logoColor=white" alt="X" /></a>
  <a href="mailto:kagangungor@dlinemedia.com"><img src="https://img.shields.io/badge/Email-kagangungor@dlinemedia.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://buymeacoffee.com/kagangungor"><img src="https://img.shields.io/badge/Sponsor-Buy_Me_A_Coffee-FFDD00?style=flat-square&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me A Coffee" /></a>
</p>

---

### Featured Projects

#### [Fern](https://github.com/kagangungor/Fern) — Physics-Animated Notch & Taskbar-Replacement Dock for Windows 11
*Productivity, media, hardware control, and AI agent awareness in one native layer for Windows 11.*

[![Release](https://img.shields.io/github/v/release/kagangungor/Fern?style=flat-square&color=16a34a&logo=github)](https://github.com/kagangungor/Fern/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/kagangungor/Fern/total?style=flat-square&color=2ea44f&logo=github)](https://github.com/kagangungor/Fern/releases)
[![Stars](https://img.shields.io/github/stars/kagangungor/Fern?style=flat-square&color=eab308&logo=github)](https://github.com/kagangungor/Fern/stargazers)
[![Stack](https://img.shields.io/badge/Stack-Rust_%C2%B7_Tauri_2_%C2%B7_React_19_%C2%B7_Win32-DEA584?style=flat-square&logo=rust&logoColor=white)](https://github.com/kagangungor/Fern)
[![License](https://img.shields.io/github/license/kagangungor/Fern?style=flat-square&color=orange)](https://github.com/kagangungor/Fern/blob/main/LICENSE)

- **Taskbar & DWM Shell Layer:** Mirrors pinned apps with live DWM window previews, browser profile splitting, native Windows system tray flyout integration, `Win+1..9` switching, per-monitor rules, and automatic taskbar restoration.
- **Quick Launcher:** Built-in Spotlight-style search (`Alt+Space`) for apps, running windows, files (optional Everything IPC), live math, web search, and bilingual quick commands.
- **Notch AI Chat & Agents (`Fernie`):** Chat with Claude, ChatGPT, or Gemini via encrypted API keys or local CLIs, with live model discovery, image attachments, and automatic fallback. Fernie tracks concurrent Claude Code sessions with inline `Allow / Deny` prompt approval.
- **Media, Calendar & Hardware:** Spring-animated notch with click-to-seek synchronized lyrics, drag-to-arrange Control Center, Calendar with tasks and `.ics` / CalDAV sync, per-app dock scroll volume mixer, DDC/CI external monitor brightness, split Bluetooth battery levels (left/right/case), Privacy Aura, and global mic mute (`Ctrl+F1`).
- **Rendering & Performance:** Solid, Frosted Glass, Liquid Glass, and Material You styles, Fullscreen Direct-Flip Protection for zero game overhead, Memory Saver mode, and English & Turkish UI.

---

#### [TRWhisper](https://github.com/kagangungor/TRWhisper) — Local Push-to-Talk AI Dictation for Windows 11
*An offline, zero-telemetry alternative to Superwhisper tuned for Turkish phonetics and developer workflows.*

[![Release](https://img.shields.io/github/v/release/kagangungor/TRWhisper?style=flat-square&color=0078D6&logo=github)](https://github.com/kagangungor/TRWhisper/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/kagangungor/TRWhisper/total?style=flat-square&color=2ea44f&logo=github)](https://github.com/kagangungor/TRWhisper/releases)
[![Stars](https://img.shields.io/github/stars/kagangungor/TRWhisper?style=flat-square&color=eab308&logo=github)](https://github.com/kagangungor/TRWhisper/stargazers)
[![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?style=flat-square&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/github/license/kagangungor/TRWhisper?style=flat-square&color=orange)](https://github.com/kagangungor/TRWhisper/blob/main/LICENSE)

- **In-Process Local Inference:** `Whisper.net` / `whisper.cpp` with NVIDIA CUDA 13 acceleration, Silero VAD, idle VRAM cleanup, and real-time live streaming overlay.
- **Turkish Phonetic Engine:** Rule-based normalization for spoken numbers, percentages, currencies, dates, times, vowel/consonant harmony suffixes, spoken punctuation, and custom jargon dictionaries.
- **Context-Aware LLM & Security:** Foreground window detection (`ForegroundAppDetector`) auto-switches personas across Ollama, Claude, OpenAI, Gemini, Groq, and DeepSeek; Windows DPAPI key encryption, pinned SHA-256 supply-chain validation, and 420+ unit tests.

---

#### [skills](https://github.com/kagangungor/skills) — Agent Skills for Claude Code, Codex, Cursor & Gemini CLI
*Small, focused `SKILL.md` files I write and use every day, packaged so any coding agent can load them.*

[![Stars](https://img.shields.io/github/stars/kagangungor/skills?style=flat-square&color=eab308&logo=github)](https://github.com/kagangungor/skills/stargazers)
[![Format](https://img.shields.io/badge/Format-Agent_Skills-D97757?style=flat-square&logo=claude&logoColor=white)](https://agentskills.io)
[![License](https://img.shields.io/github/license/kagangungor/skills?style=flat-square&color=orange)](https://github.com/kagangungor/skills/blob/main/LICENSE)

- **One-Command Install:** `npx skills add kagangungor/skills` installs into most coding agents; each skill can also be installed on its own.
- **Scanned Before Publishing:** Every skill ships with an [NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector) security report, plus a skill that scans third-party skills before they are installed.
- **Practical Coverage:** Accessible UI rules, design references, skill discovery, and Supabase Row Level Security.

---

### Technical Stack

| Domain | Technologies & Capabilities |
|---|---|
| **Systems & Native Windows** | Rust, C# (.NET 9), Win32 APIs (`DWM`, `WH_KEYBOARD_LL`, `SendInput`, Shell & Registry), COM, Core Audio, DDC/CI, Multi-Monitor Geometry, Everything IPC, CalDAV / `.ics` |
| **Desktop UI & Rendering** | Tauri 2 (WebView2), WPF / XAML, React 19, TypeScript, Tailwind CSS, Framer Motion, English & Turkish i18n |
| **Local AI & Audio DSP** | Whisper.net, `whisper.cpp`, NVIDIA CUDA 13, Silero VAD, Ollama, Multi-LLM Orchestration & In-App Chat (Claude, Gemini, OpenAI, Groq, DeepSeek), Claude Code Hooks |
| **Security & Integrity** | Windows DPAPI, Windows Credential Manager, SHA-256 Binary Verification, Authenticode Validation, Authenticated Local IPC |
| **Agent Tooling** | Agent Skills (`SKILL.md`), skills CLI, NVIDIA SkillSpector, Claude Code, Codex, Cursor, Gemini CLI |
| **Tooling & Packaging** | Vite, GitHub Actions, NSIS, Inno Setup, PowerShell |

---

### Engineering Principles

- **Local-First & Zero-Telemetry:** Desktop tools should respect user privacy by default and remain functional offline.
- **Fail-Closed Security & Clean Lifecycle:** From DPAPI-protected keys and pinned checksums to safe shell integration and clean taskbar restoration.
- **Native Performance & Polish:** Combining systems-level Rust / .NET runtimes with responsive UI motion and audio/DSP intuition.

---

<p align="center">
  <sub>If any of my open-source projects are useful to you, consider starring a repository or <a href="https://buymeacoffee.com/kagangungor">buying me a coffee</a>.</sub>
</p>
