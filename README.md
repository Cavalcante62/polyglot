# Polyglot — Adaptive AI Language Tutor Plugin

An adaptive, local-first language tutor plugin for **Google Antigravity**, **Claude Code**, and **OpenAI Codex**.

Polyglot supports **9 built-in languages** — German/Deutsch, English, Italian/Italiano, Spanish/Español, French/Français, Japanese/日本語, Korean/한국어, Mandarin Chinese/中文, and Brazilian Portuguese/Português (Brasil) — plus **any additional language** you register, and lets you switch your native support language at any time.

---

## Why Polyglot?

Unlike generic chat prompts or gamified flashcards, Polyglot combines structured pedagogy with deterministic, transparent local memory in plain Markdown:

- **Period-Based Mastery (Formula B) & Different-Days Rule:** Items advance to `[learned]` only after consecutive hit periods (`H`) across **3+ distinct calendar days**, verified **active production** (`prod: yes`), and strong hit-to-error balance/width ratios — never from guessing multiple choice twice in one minute.
- **Negative-Weight Reviews (Method 1):** Mastered `[learned]` concepts are **never demoted**. If you slip later, they accumulate severity-weighted negative `debt` and rise to the top of your priority review queue based on severity, frequency, and days elapsed.
- **Deterministic Python Engine (Zero Dependencies):** Bundled Python 3.9+ stdlib scripts handle exact dates, Formula B promotions, Method 1 sorting, offline book/subtitle extraction, audio practice, and update checks — no `pip install` or API keys required.
- **Cross-Language Mode & Pedagogical Weight Matrix:** Study related languages together (e.g., `EN ↔ DE`, `PT-BR ↔ ES ↔ IT ↔ FR`, `JA ↔ KO ↔ ZH`) using weighted priorities tailored to your goals, profession, and interests.
- **Cultural Immersion Targets (`polyglot-target`):** Prepare vocabulary specifically to read a book (`.epub`, `.txt`, `.md`, `.pdf`, `.csv`, Project Gutenberg, Wikisource) or understand a movie/series (`.srt`, `.vtt`, `.ass`, `.txt`), organized chronologically or by 80%/90%/95% frequency coverage, with **Maximum**, **Medium**, or **Low** priority relative to your CEFR plan.
- **Real Audio & Voice Practice (`polyglot-voice`):** Practice **Dictation** (listening without seeing the text), **Shadowing** (pronunciation & rhythm), and **Spoken Conversation** using local/neural TTS (`edge-tts`, `piper`, `espeak-ng`) and microphone recording (`arecord`/`ffmpeg`).
- **Streamlined Music Study (`polyglot-music`):** Direct player and lyrics/translation links across 6 platforms (YouTube, YouTube Music, Spotify, Apple Music, Deezer, Amazon Music), brief context, and *Train with the Lyrics* mode.

---

## Download & Install

Download the `.zip` for your platform from the **[Latest Release](https://github.com/Cavalcante62/polyglot/releases/latest)**:

| Platform | Package | Starting Command |
| --- | --- | --- |
| **Google Antigravity** | `antigravity_polyglot.zip` | `/polyglot` |
| **Claude Code** | `claude-polyglot.zip` | `/polyglot:polyglot` |
| **OpenAI Codex** | `gpt-polyglot.zip` | `polyglot` |

### Quick Install with Any AI Agent (1-Paste Prompt)

After downloading your `.zip`, paste this prompt into Antigravity, Claude Code, or Codex:

```text
Download and install the latest Polyglot plugin directly from GitHub for your platform. Execute the terminal/shell commands yourself — do not just explain the steps.

Choose the asset matching your platform:
- Antigravity (Gemini): `https://github.com/Cavalcante62/polyglot/releases/latest/download/antigravity_polyglot.zip`
- Claude Code (Claude): `https://github.com/Cavalcante62/polyglot/releases/latest/download/claude-polyglot.zip`
- Codex (GPT): `https://github.com/Cavalcante62/polyglot/releases/latest/download/gpt-polyglot.zip`

Follow these steps (use `~` on Linux/macOS or `%USERPROFILE%` on Windows):
1. Download the matching `.zip` to a temporary path using `curl -fsSL -o` (Linux/macOS) or `Invoke-WebRequest -OutFile` (Windows PowerShell). If a local copy already exists in the current directory or `~/Downloads`, you may use it instead.
2. Inspect the archive before extracting and strip the top-level folder inside the `.zip` so you never create double-nested directories (e.g., never `polyglot/antigravity_polyglot/plugin.json`).
3. Install according to your platform:
   - Antigravity: extract into `~/.gemini/config/plugins/polyglot/` so `plugin.json`, `skills/`, and `docs/` sit directly at its root.
   - Claude Code: extract into `~/.claude/plugins/claude-polyglot/` (with `.claude-plugin/plugin.json` and `skills/` at its root), run `claude plugin validate ~/.claude/plugins/claude-polyglot` if available, and give me the load command (`claude --plugin-dir ~/.claude/plugins/claude-polyglot`).
   - Codex: extract into `~/.codex/plugins/gpt-polyglot/` (with `.codex-plugin/plugin.json`, `.agents/plugins/marketplace.json`, and `skills/` at its root), then run `codex plugin marketplace add ~/.codex/plugins/gpt-polyglot` and `codex plugin add polyglot@polyglot-local` (or guide me to add **Polyglot Local** via `/plugin` or the Codex app if that CLI subcommand differs).
4. Verify that the platform manifest (`plugin.json`, `.claude-plugin/plugin.json`, or `.codex-plugin/plugin.json`), `skills/polyglot/SKILL.md`, and `docs/user_manual.md` exist in the installed directory, then delete the temporary `.zip`.
5. Report the installed path, remind me to restart/reload the app (and enable the plugin under Plugins/Customizations if needed), and give the starting command (`/polyglot`, `/polyglot:polyglot`, or `polyglot`).
```

## Skills Overview

| Skill | What it does |
| --- | --- |
| `polyglot` | Single entry point and intent router |
| `polyglot-language` | Study language / Cross-Language setup, CEFR diagnostic (A1–C2), interests & teaching weights |
| `polyglot-native-language` | Switch support language for explanations, menus, and skill descriptions |
| `polyglot-add` | Register any additional study language |
| `polyglot-chat` | Conversation, roleplay, mixed-language unlocking, active self-correction & natural phrasing |
| `polyglot-quiz` | One-question-at-a-time drills (**Mixed**, **Open-Ended**, or **Multiple Choice**) & CEFR placement |
| `polyglot-plan` | CEFR-aligned study plan and weekly cycles (Present, Past, Future, Everyday Expressions) |
| `polyglot-review` | Progress scoreboard, 5-item priority review drill (Method 1), goals & immersion recommendations |
| `polyglot-music` | Player & translation links (6 platforms), brief context, *Train with the Lyrics* & song Q&A |
| `polyglot-target` | Book & movie/series vocabulary extraction and priority integration (`Maximum` / `Medium` / `Low`) |
| `polyglot-voice` | Real-audio **Dictation**, **Shadowing**, and **Spoken Conversation** |
| `polyglot-manual` | Concise User Manual summary in chat (with pointer to `docs/technical_manual.md`) |
| `polyglot-update` | Checks official `Cavalcante62/polyglot` releases, shows changelog, and guides safe updates |

---

## Recommended AI Models & Reasoning Effort

| Platform | Primary Recommended Model | Reasoning Effort | Faster Alternative | Heavy Alternative (C1–C2 / 3-lang) |
| --- | --- | :---: | --- | --- |
| **Gemini (Antigravity)** | **Gemini 4 Hydrogen** | **Medium** | Gemini 4 Hydrogen (Low) | Gemini 4 Neon (Medium) |
| **Claude (Claude Code)** | **Claude Sonnet 5.5** | **Medium** | Claude Sonnet 5.5 (Low) | Claude Opus 5.5 (Medium) |
| **GPT (Codex)** | **`gpt-6.2-sol`** *(or **`gpt-6.3-astra`**)* | **`medium`** | `gpt-6.2-sol` (`low`) | `gpt-6.3-astra` (`medium`) |

> **Medium** keeps conversations fast while reliably running local scripts and interactive prompts without spoilers.

---

## Local-First & Private

All of your study state (`polyglot_profile.md`, `polyglot_plan_<id>.md`, and `polyglot_target_<id>_<slug>.md`) stays locally in your workspace as human-readable Markdown. Updates never overwrite your personal study files.

---

## Contributing & License

- **Contributing:** See [CONTRIBUTING.md](CONTRIBUTING.md).
- **License:** Licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE.md) — free for personal, educational, and noncommercial use. Commercial use or resale requires prior written permission from the author.
