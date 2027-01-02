# Houdini AI Assistant (v1.0.0)

### Unleash Your Creativity. Save Time in Progress.

**A production-minded AI copilot built inside SideFX Houdini 22 to clear technical obstacles, debug cook issues, accelerate VEX coding, and cut repetitive setup work.**

SideFX Houdini 22 · Windows & Linux · 4 AI Providers · FX Houdini MCP · **Author:** `dairycowcat` · **[Download 7-Day Free Trial](https://github.com/dairycowcat/houdini-ai-assistant-release/releases/latest)** · **[Buy License](https://dairycowcat.gumroad.com/l/houdini-ai-assistant)**

---

## Built for Real Studio Workflows — Not a "One-Prompt Magic Button"

Real FX and lookdev shots are iterative and art-directed. **Houdini AI Assistant** isn't designed to replace your artistic eye with a single blind prompt — it's built from a **production studio perspective** to remove the slow, technical friction that pulls you out of the creative zone.

Spend less time fighting syntax errors, hunting down wiring bugs, or plumbing repetitive parameters — and more time shaping motion, timing, and final look.

---

### 1. VEX Coding & Live SOP Iteration

![VEX Coding & Live SOP Iteration](docs/screenshots/01-hero-prompt-to-viewport.webp)

- Generate, debug, or refactor VEX wrangles directly inside Houdini without breaking flow.
- 1-click **`Apply to Wrangle`** with single-step Houdini **Undo**, plus live SOP network and viewport updates.

### 2. Interactive Procedural Controls

![Interactive Procedural Controls](docs/screenshots/02-procedural-building-controls.webp)

- Build procedural blockouts, wire clean artist sliders, and iterate parameters interactively in Houdini 22.
- Switch freely between read-only **`Ask`** mode (debug & inspect) and **`Build`** mode (live edits with **`Undo`**).

### 3. AI-Planned HDA Packager

![AI-Planned HDA Packager](docs/screenshots/03-ai-hda-packager.webp)

- Skip repetitive HDA parameter plumbing: select a working subnet → **`Plan HDA`** → organize key controls upstream → downstream into **`Source → Simulation → Lookdev`** tabs, ready to promote or save as a `.hda`.

### 4. 3-Step GUI Setup & 4 AI Providers

![3-Step GUI Setup & 4 AI Providers](docs/screenshots/04-providers-and-setup.webp)

- All-in-one dark Setup GUI for **Windows** & **Linux (no `sudo`)**, in-app **Setup Guide Hub**, and clickable **5-Hour & Weekly** quota rings.
- Supports **Google Antigravity (`agy`, free tier)**, **Codex (GPT, free tier)**, **Claude**, and 100% free offline **Local LLM** (**Ollama**, **LM Studio**, **llama.cpp**).

---

## 3-Step Install (Houdini 22 · Windows & Linux)

1. **Download & Extract** [Houdini-AI-Assistant-Portable-v1.0.0.zip](https://github.com/dairycowcat/houdini-ai-assistant-release/releases/latest) and close Houdini.
2. **Run Setup GUI:** double-click `install-houdini-ai-assistant_win.bat` (Windows) or run `bash install-houdini-ai-assistant_linux.sh` (Linux, no `sudo`).
3. **Launch:** Open Houdini → **`FX Assistant`** shelf → **AI Assistant**.

<details>
<summary><b>Manual / Headless CLI Fallback (Windows & Linux — no sudo)</b></summary>

- **Windows:** `py -3.13 install.py --cli`
- **Linux (no `sudo`):** `python3 install.py --cli` (or `hython install.py --cli`)
- **FX Houdini MCP:** `py -3.13 -m pip install fxhoudinimcp==2.16.0 && py -3.13 -m fxhoudinimcp install` (Windows) · `python3 -m pip install --user fxhoudinimcp==2.16.0 && python3 -m fxhoudinimcp install` (Linux)
- **AGY:** Install from https://antigravity.google → `agy login` → click **Register MCP in AGY**.
- **Codex / Local LLM:** Install Node.js LTS → `npm install -g @openai/codex` → `codex login`.
- **Claude:** `winget install Anthropic.ClaudeCode` (Windows) or `curl -fsSL https://claude.ai/install.sh | bash` (Linux) → `claude auth login`.

</details>

---

## 7-Day Free Trial & Licensing

- **7-Day Free Trial:** Starts automatically on first launch — 1 per PC, no credit card required.
- **Indie:** 1 active PC seat (transferable anytime via **License → Deactivate this PC**).
- **Studio:** 5 active PC seats.
- **1-Click In-App HTTPS Updates:** SHA-256 verified updates directly inside Houdini.
- **Purchase / Download:** [https://dairycowcat.gumroad.com/l/houdini-ai-assistant](https://dairycowcat.gumroad.com/l/houdini-ai-assistant)

*(Cloud AI plans/API keys are separate; **Google Antigravity** and **Codex (GPT)** offer free tiers subject to provider limits. **Local LLM** runs 100% free and offline on your hardware.)*

**Author:** `dairycowcat` · **Support:** `dairycowcat@gmail.com`
