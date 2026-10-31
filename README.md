# Hi there, I'm Kağan Güngör 👋

**Systems & Desktop Engineer | Local AI & Low-Latency Architecture | Open-Source Contributor**

I specialize in building high-performance, zero-telemetry native desktop applications, low-latency audio/speech pipelines, and offline-first AI integrations. Focused on system-level .NET 9 / C#, Rust, deep Win32 interop, on-device GPU acceleration, and secure zero-trust architectures.

---

### 🚀 Featured Projects & Open-Source Work

#### 🎙️ [TRWhisper](https://github.com/kagangungor/TRWhisper) — Local Push-to-Talk AI Dictation for Windows 11
*A completely local, privacy-first voice dictation suite built for Windows 11 and tuned for Turkish phonetics — an offline, zero-telemetry alternative to Superwhisper.*

[![GitHub Release](https://img.shields.io/github/v/release/kagangungor/TRWhisper?color=0078D6&logo=github&style=flat-square)](https://github.com/kagangungor/TRWhisper/releases/latest)
[![GitHub Stars](https://img.shields.io/github/stars/kagangungor/TRWhisper?color=yellow&logo=github&style=flat-square)](https://github.com/kagangungor/TRWhisper/stargazers)
[![Downloads](https://img.shields.io/github/downloads/kagangungor/TRWhisper/total?color=2ea44f&logo=github&style=flat-square)](https://github.com/kagangungor/TRWhisper/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows_11_x64-0078D6?logo=windows11&logoColor=white&style=flat-square)](https://github.com/kagangungor/TRWhisper)
[![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet&logoColor=white&style=flat-square)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/github/license/kagangungor/TRWhisper?color=orange&style=flat-square)](https://github.com/kagangungor/TRWhisper/blob/main/LICENSE)

> 🆕 **Latest: [v2.2.0](https://github.com/kagangungor/TRWhisper/releases/tag/v2.2.0)** — spoken punctuation, rapid dictation-language switching, active window persona auto-detection, multi-LLM support (Claude, OpenAI, Gemini, Groq, DeepSeek, Ollama), searchable dictation history, and supply-chain integrity hardening.

- ⚡ **In-Process Whisper.net & CUDA 13:** Near-instant local transcription (~2–3s on GPU) with in-process Whisper.net engine and automatic idle VRAM cleanup.
- 🌊 **Real-Time Live Streaming Preview:** Words stream dynamically into a floating overlay pill with real-time waveform visualization before text insertion.
- 🤖 **Context-Aware Personas & Active Window Detection:** Auto-detects foreground windows (VS Code, Visual Studio, Outlook, Windows Terminal, etc.) and auto-switches LLM post-processing personas (Clean, Code, Email, Bulleted Summary, Translation, AI Assistant).
- 🗣️ **Spoken Punctuation & Fast Language Switch:** Natural voice punctuation commands ("nokta", "virgül", "yeni satır") and single-hotkey cycling across Turkish, English, German, French, and Auto-detection.
- 📖 **Phonetic Normalization Engine:** Comprehensive rule-based Turkish grammar/suffix vowel harmony, date/currency/percentage formatting, paired with custom phonetic jargon dictionaries.
- 🔒 **Zero-Telemetry & DPAPI Security:** Offline-first architecture where audio never leaves the machine. Cloud keys are encrypted with Windows DPAPI (machine/user bound) and never sent over plain HTTP.
- 🛡️ **Supply-Chain Integrity:** Fail-closed pinned SHA-256 binary validation, Authenticode verification, single-line terminal paste safety, and 420+ automated unit tests.

👉 **[Explore TRWhisper on GitHub](https://github.com/kagangungor/TRWhisper)**

---

#### 🦀 [Nectar](https://github.com/kagangungor/Nectar) *(Fork & Contributor)* — Physics-Animated Dynamic Notch & Dock for Windows
*A reactive, physics-animated notch and desktop dock built in Rust designed to elevate and replace the traditional Windows taskbar.*

[![Upstream](https://img.shields.io/badge/Upstream-kua8%2FNectar-DEA584?logo=rust&logoColor=white&style=flat-square)](https://github.com/kua8/Nectar)
[![Language](https://img.shields.io/badge/Language-Rust-orange?logo=rust&logoColor=white&style=flat-square)](https://www.rust-lang.org/)
[![Platform](https://img.shields.io/badge/Platform-Windows%2011-0078D6?logo=windows11&logoColor=white&style=flat-square)](https://github.com/kagangungor/Nectar)

- 🪟 **System Tray Flyout Optimization:** Engineered responsive Win32 tray flyout placement, edge-screen bounds calculation, and animation timing.
- 🛡️ **Lifecycle & Settings Hardening:** Implemented atomic settings import/export, resilient process termination, clean uninstallation routines, and robust weather service fallbacks.
- ⏱️ **Timer & Pomodoro Notch Progress Bar:** Built dynamic visual edge progress tracking directly onto the notch interface.
- 🔊 **Interactive Scroll Controls:** Added mouse-wheel scrolling directly over volume and brightness sliders for frictionless adjustments.
- 🇹🇷 **Localization (i18n):** Contributed full Turkish language support and localization infrastructure.

👉 **[Check Out My Contributions to Nectar](https://github.com/kua8/Nectar/pulls?q=author%3Akagangungor+OR+author%3AArmone0)**

---

### 🛠️ Tech Stack & Technical Competencies

| Domain | Technologies, Frameworks & Protocols |
|---|---|
| **Core & Systems** | C# (.NET 9), Rust, C++, Win32 / Native APIs (`WH_KEYBOARD_LL`, `SendInput`, Shell Hooks), Multithreading & Async Pipelines, Zero-Leak Memory Auditing |
| **Desktop UI / UX** | WPF (Windows Presentation Foundation), Modern XAML, Dynamic Notches & Docks, Custom Floating Overlays, Windows System Tray & Shell Integration |
| **Local AI & Audio DSP** | Whisper.net, whisper.cpp, NVIDIA CUDA 13, Silero VAD, On-Device SLMs (Ollama), Multi-LLM Orchestration (Claude, Gemini, OpenAI, DeepSeek, Groq), Low-Latency Audio Streaming |
| **Security & Architecture** | Zero-Trust Design, Windows DPAPI Encryption, Cryptographic Checksum (SHA-256) Verification, Backend AI Proxy Gateways, Rate Limiting & Input Sanitization |
| **Web & Backend** | PHP, TypeScript, Modern CSS/JS, REST APIs, Micro-Architectures, Server-to-Server Proxying |
| **Tooling & DevOps** | Git & GitHub Actions, Visual Studio, VS Code, Inno Setup (Pascal Scripting), PowerShell, Linux / Windows Terminal |

---

### 🔭 Current Focus & Engineering Interests

- 🚀 **On-Device Local AI:** Reducing latency in edge voice-to-text, streaming inference, and specialized local SLMs without external API dependencies.
- 🦀 **Rust Desktop Tooling:** Exploring high-performance Windows desktop widgets, hooks, and hardware-accelerated animations in Rust.
- 🧩 **Deep Windows OS Internals:** Bridging system-level Win32 hooks seamlessly with modern .NET 9 runtimes.
- 🎵 **Audio Engineering & DSP:** Combining music production intuition with algorithmic audio processing and real-time visualization.

---

### 📊 GitHub Activity & Statistics

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=kagangungor&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Kağan Güngör GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kagangungor&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</p>

---

### 📬 Connect with Me

<p align="left">
  <a href="https://kagangungor.com">
    <img src="https://img.shields.io/badge/Website-kagangungor.com-181717?style=flat-square&logo=googlechrome&logoColor=white" alt="Website" />
  </a>
  <a href="https://linkedin.com/in/kagangungor208">
    <img src="https://img.shields.io/badge/LinkedIn-Kağan_Güngör-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://x.com/kaganismy">
    <img src="https://img.shields.io/badge/X-@kaganismy-000000?style=flat-square&logo=x&logoColor=white" alt="X (Twitter)" />
  </a>
  <a href="mailto:kagangungor@dlinemedia.com">
    <img src="https://img.shields.io/badge/Email-kagangungor@dlinemedia.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://buymeacoffee.com/kagangungor">
    <img src="https://img.shields.io/badge/Buy_Me_A_Coffee-FFDD00?style=flat-square&logo=buy-me-a-coffee&logoColor=black" alt="Buy Me A Coffee" />
  </a>
</p>

---

### 💖 Support My Open-Source Work

If my open-source projects or contributions have been helpful to you, consider supporting continued development:

<a href="https://buymeacoffee.com/kagangungor" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="42">
</a>

<br/><br/>

⭐ *Feel free to explore my repositories, test out the tools, or drop a star if you find something useful!*
