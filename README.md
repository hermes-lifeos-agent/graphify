<p align="center">
  <a href="https://graphifylabs.ai"><img src="https://raw.githubusercontent.com/safishamsi/graphify/v4/docs/logo-text.svg" width="260" height="64" alt="Graphify"/></a>
</p>

<p align="center">
  🇺🇸 <a href="README.md">English</a> | 🇨🇳 <a href="docs/translations/README.zh-CN.md">简体中文</a> | 🇯🇵 <a href="docs/translations/README.ja-JP.md">日本語</a> | 🇰🇷 <a href="docs/translations/README.ko-KR.md">한국어</a> | 🇩🇪 <a href="docs/translations/README.de-DE.md">Deutsch</a> | 🇫🇷 <a href="docs/translations/README.fr-FR.md">Français</a> | 🇪🇸 <a href="docs/translations/README.es-ES.md">Español</a> | 🇮🇳 <a href="docs/translations/README.hi-IN.md">हिन्दी</a> | 🇧🇷 <a href="docs/translations/README.pt-BR.md">Português</a> | 🇷🇺 <a href="docs/translations/README.ru-RU.md">Русский</a> | 🇸🇦 <a href="docs/translations/README.ar-SA.md">العربية</a> | 🇮🇷 <a href="docs/translations/README.fa-IR.md">فارسی</a> | 🇮🇹 <a href="docs/translations/README.it-IT.md">Italiano</a> | 🇵🇱 <a href="docs/translations/README.pl-PL.md">Polski</a> | 🇳🇱 <a href="docs/translations/README.nl-NL.md">Nederlands</a> | 🇹🇷 <a href="docs/translations/README.tr-TR.md">Türkçe</a> | 🇺🇦 <a href="docs/translations/README.uk-UA.md">Українська</a> | 🇻🇳 <a href="docs/translations/README.vi-VN.md">Tiếng Việt</a> | 🇮🇩 <a href="docs/translations/README.id-ID.md">Bahasa Indonesia</a> | 🇸🇪 <a href="docs/translations/README.sv-SE.md">Svenska</a> | 🇬🇷 <a href="docs/translations/README.el-GR.md">Ελληνικά</a> | 🇷🇴 <a href="docs/translations/README.ro-RO.md">Română</a> | 🇨🇿 <a href="docs/translations/README.cs-CZ.md">Čeština</a> | 🇫🇮 <a href="docs/translations/README.fi-FI.md">Suomi</a> | 🇩🇰 <a href="docs/translations/README.da-DK.md">Dansk</a> | 🇳🇴 <a href="docs/translations/README.no-NO.md">Norsk</a> | 🇭🇺 <a href="docs/translations/README.hu-HU.md">Magyar</a> | 🇹🇭 <a href="docs/translations/README.th-TH.md">ภาษาไทย</a> | 🇺🇿 <a href="docs/translations/README.uz-UZ.md">Oʻzbekcha</a> | 🇹🇼 <a href="docs/translations/README.zh-TW.md">繁體中文</a> | 🇵🇭 <a href="docs/translations/README.fil-PH.md">Filipino</a>
</p>

<p align="center">
  <a href="https://www.ycombinator.com/companies/graphify"><img src="https://img.shields.io/badge/Y%20Combinator-S26-F0652F?style=flat&logo=ycombinator&logoColor=white" alt="YC S26"/></a>
  <a href="https://safishamsi.gumroad.com/l/qetvlo"><img src="https://img.shields.io/badge/Book-The%20Memory%20Layer-2ea44f?style=flat&logo=gitbook&logoColor=white" alt="The Memory Layer"/></a>
  <a href="https://github.com/safishamsi/graphify/actions/workflows/ci.yml"><img src="https://github.com/safishamsi/graphify/actions/workflows/ci.yml/badge.svg?branch=v8" alt="CI"/></a>
  <a href="https://pypi.org/project/graphifyy/"><img src="https://img.shields.io/pypi/v/graphifyy" alt="PyPI"/></a>
  <a href="https://pepy.tech/project/graphifyy"><img src="https://img.shields.io/pepy/dt/graphifyy?color=blue&label=downloads" alt="Downloads"/></a>
  <a href="https://github.com/sponsors/safishamsi"><img src="https://img.shields.io/badge/sponsor-safishamsi-ea4aaa?logo=github-sponsors" alt="Sponsor"/></a>
</p>

---

**Graphify** turns any folder of code, docs, PDFs, images, or videos into a **queryable knowledge graph** you can explore in your AI coding assistant.

Type `/graphify .` and get:

- `graph.html` — interactive graph you can click and search
- `GRAPH_REPORT.md` — key concepts, surprising connections, suggested questions
- `graph.json` — the full graph for programmatic use

Works with: **Claude Code, Codex, OpenCode, Cursor, Gemini CLI, GitHub Copilot, Aider, Devin, Hermes**, and many more.

---

## Quick Start

```bash
# 1. Install
uv tool install graphifyy

# 2. Register with your AI assistant
graphify install

# 3. Use it
/graphify .
```

That's it. You'll get `graphify-out/` with the three files above.

---

## Prerequisites

| Requirement | Minimum     | Install command                          |
|-------------|-------------|------------------------------------------|
| Python      | 3.10+       | [python.org](https://www.python.org/downloads/) |
| uv (recommended) | any     | `curl -LsSf https://astral.sh/uv/install.sh \| sh` |
| pipx (alternative) | any    | `pip install pipx`                       |

**Platform quick installs:**

- **macOS**: `brew install python@3.12 uv`
- **Windows**: `winget install astral-sh.uv`
- **Ubuntu/Debian**: `sudo apt install python3.12 python3-pip pipx`

---

## Installation

**Official package:** `graphifyy` (double-y on PyPI). The CLI command is `graphify`.

```bash
# Recommended
uv tool install graphifyy

# Alternative
pipx install graphifyy
```

Then register the skill:

```bash
graphify install
```

**Project-scoped install** (writes to `.claude/skills/graphify/`):

```bash
graphify install --project
graphify install --project --platform codex
```

### Platform-specific install commands

| Platform                  | Command                                      |
|---------------------------|----------------------------------------------|
| Claude Code               | `graphify install`                           |
| Codex                     | `graphify install --platform codex`          |
| OpenCode                  | `graphify install --platform opencode`       |
| Cursor                    | `graphify cursor install`                    |
| Gemini CLI                | `graphify install --platform gemini`         |
| Aider                     | `graphify install --platform aider`          |
| GitHub Copilot CLI        | `graphify install --platform copilot`        |
| VS Code Copilot Chat      | `graphify vscode install`                    |
| Hermes                    | `graphify install --platform hermes`         |
| Devin CLI                 | `graphify devin install`                     |
| Kimi Code                 | `graphify install --platform kimi`           |

> **PowerShell users**: Use `graphify .` (not `/graphify .`).

> **Command not found?** Use `uv tool install graphifyy` or `pipx install graphifyy`. Both put the CLI on your PATH.

---

## Common Commands

| Command                        | What it does                                      |
|--------------------------------|---------------------------------------------------|
| `graphify .`                   | Build the knowledge graph                         |
| `graphify update .`            | Update the graph (fast, AST-only)                 |
| `graphify export callflow-html`| Generate architecture diagram with Mermaid        |
| `graphify hook install`        | Install git hooks for automatic updates           |

---

## Troubleshooting

**"graphify: command not found"**  
→ Run `uv tool install graphifyy` or `pipx install graphifyy`.

**ModuleNotFoundError after using `pip install`**  
→ Prefer `uv tool install` or `pipx install` — they isolate the environment.

**Graph looks empty or broken**  
→ Make sure you ran the command from the root of your project folder.

**Want to reset everything?**  
Delete the `graphify-out/` folder and run `graphify .` again.

---

## What You Get

After running `/graphify .` you receive:

1. **graph.html** — Open in any browser. Click nodes, filter, search.
2. **GRAPH_REPORT.md** — High-level summary with key insights and questions to ask.
3. **graph.json** — Machine-readable full graph.

For architecture diagrams:

```bash
graphify export callflow-html
```

---

## Links

- Website: https://graphifylabs.ai
- GitHub: https://github.com/safishamsi/graphify
- PyPI: https://pypi.org/project/graphifyy/
- Book: *The Memory Layer* (Safi Shamsi)

---

**License:** MIT  
**Maintained by:** Safi Shamsi

*Last updated: 2026-06-22 — Documentation optimized for clarity and scannability.*