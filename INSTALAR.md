# Como instalar o Human Outreach Writer (HOW)

Antes, veja [o que vem de terceiros e o que roda sozinho](README.pt-BR.md).

## Claude Code

```
/plugin marketplace add felipeleaos/how-human-outreach-writer
```

```
/plugin install how@how-human-outreach-writer
```

Pelo terminal: `claude plugin marketplace add felipeleaos/how-human-outreach-writer` e `claude plugin install how@how-human-outreach-writer`.
Atualizar: `claude plugin marketplace update how-human-outreach-writer` e `claude plugin update how@how-human-outreach-writer`.

## Claude no site, app e Cowork

**Customize > Plugins > Add marketplace**, cole `https://github.com/felipeleaos/how-human-outreach-writer` e instale.
Uma skill só: baixe o .zip na página de [releases](https://github.com/felipeleaos/how-human-outreach-writer/releases) e envie em
**Plugins > Add > Upload plugin** ou **Customize > Skills > Upload a skill**. Precisa de execução de código ligada.
Skills que usam programas do seu computador pedem Claude Code ou Cowork.

## OpenAI Codex

```
codex plugin marketplace add felipeleaos/how-human-outreach-writer
codex plugin add how@how-human-outreach-writer
```

## Gemini CLI, Cursor, GitHub Copilot e outros

```
npx skills add felipeleaos/how-human-outreach-writer -a gemini-cli -a cursor -a github-copilot
```

Sem Node: copie a pasta de cada skill para `~/.agents/skills/` (Gemini CLI e Codex), `~/.claude/skills/` (Claude)
ou `~/.copilot/skills/` (Copilot).

Skills: filtro-bastidor, humanizer, mensagens-por-canal.

## O que foi testado

Claude Code e Codex CLI, a partir de pasta local. Site e app do Claude, Gemini CLI, Cursor e Copilot seguem a
documentação e não foram executados.
