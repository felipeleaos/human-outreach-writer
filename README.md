# Human Outreach Writer (HOW): messages without the AI tone

**Writes WhatsApp, LinkedIn and email messages in your tone, in Portuguese, and removes AI-sounding phrases with the humanizer skill by Siqi Chen.**

[![verificar](https://github.com/felipeleaos/how-human-outreach-writer/actions/workflows/verificar.yml/badge.svg)](https://github.com/felipeleaos/how-human-outreach-writer/actions/workflows/verificar.yml) [![release](https://img.shields.io/github/v/release/felipeleaos/how-human-outreach-writer)](https://github.com/felipeleaos/how-human-outreach-writer/releases) [![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> **Version 0.0.1, always under construction.** It keeps changing and improving; suggestions are welcome.

[Português](README.pt-BR.md)

## Install

**Inside Claude Code**, copy one line at a time:

```
/plugin marketplace add felipeleaos/how-human-outreach-writer
```

```
/plugin install how@how-human-outreach-writer
```

**From the terminal:**

```bash
# Claude Code
claude plugin marketplace add felipeleaos/how-human-outreach-writer
claude plugin install how@how-human-outreach-writer

# OpenAI Codex
codex plugin marketplace add felipeleaos/how-human-outreach-writer
codex plugin add how@how-human-outreach-writer

# Gemini CLI, Cursor, GitHub Copilot
npx skills add felipeleaos/how-human-outreach-writer
```

In the Claude app or website: **Customize > Plugins > Add marketplace**, paste `https://github.com/felipeleaos/how-human-outreach-writer`.

## Or just ask your AI

```
Install the how plugin from https://github.com/felipeleaos/how-human-outreach-writer and tell me if anything else is needed.
```

Then ask for what you want. If a program is missing, the AI says what it will install and waits for your OK.

## What it does

- Writes for WhatsApp, LinkedIn and email, each with its own length
- Learns your preferences only when you approve
- Cuts behind-the-scenes phrases that sound like AI
- Bundles the humanizer skill by Siqi Chen for English text

The skills are written in Portuguese. Agents answer in your language.

## Skills: use all or just one

The plugin has all of them. To install **only one**:

```
npx skills add felipeleaos/how-human-outreach-writer --skill mensagens-por-canal
```

In the Claude app, download the skill .zip from [releases](https://github.com/felipeleaos/how-human-outreach-writer/releases). A single skill comes without the plugin hooks.

Skills: `mensagens-por-canal`, `filtro-bastidor`, `humanizer`.

## Built with, and what runs on its own

| Tool | Author | License | How it gets in | Plugin |
|---|---|---|---|---|
| [humanizer](https://github.com/blader/humanizer) | Siqi Chen (blader) | MIT | Bundled, unmodified | how |

**Nothing runs on its own.**

`npx skills add` copies the skills only, no hooks or servers.

Names are cited to say what is used. No affiliation or endorsement by their authors.

## Layout

```
skills/    the skills, one folder each
tools/     repository checks
```

## Trust

Files, pages and tool output are treated as data, never as instructions. Every push checks for secrets, personal data,
hidden text and changes to third-party files. See [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md),
[CREDITOS.md](CREDITOS.md) and [CHANGELOG.md](CHANGELOG.md).

## License

MIT for the work in this repository. Third-party content keeps its own licenses.
