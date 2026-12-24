# Human Outreach Writer (HOW): WhatsApp, LinkedIn e e-mail sem cara de IA

**Escreve para WhatsApp, LinkedIn e e-mail no seu tom e tira a cara de IA.**

[![verificar](https://github.com/felipeleaos/how-human-outreach-writer/actions/workflows/verificar.yml/badge.svg)](https://github.com/felipeleaos/how-human-outreach-writer/actions/workflows/verificar.yml) [![release](https://img.shields.io/github/v/release/felipeleaos/how-human-outreach-writer)](https://github.com/felipeleaos/how-human-outreach-writer/releases) [![license](https://img.shields.io/badge/license-MIT-green)](LICENSE)

> **Versão 0.0.1, sempre em construção.** Segue mudando e melhorando; sugestões são bem-vindas.

[English](README.md)

**Para quem:** Quem precisa escrever rápido e bem, inclusive para quem ainda não conhece.

## Instalar

**Dentro do Claude Code**, copie uma linha de cada vez:

```
/plugin marketplace add felipeleaos/how-human-outreach-writer
```

```
/plugin install how@how-human-outreach-writer
```

Outros sistemas: [INSTALAR.md](INSTALAR.md).

## Só peça para a sua IA

```
Instale o plugin how de https://github.com/felipeleaos/how-human-outreach-writer e me diga se precisa de mais alguma coisa.
```

Depois é só pedir o que você quer. Se faltar algum programa, a IA diz o que vai instalar e espera o seu ok.

## O que faz

- Escreve para WhatsApp, LinkedIn e e-mail com o tamanho de cada um
- Aprende as suas preferências só quando você aprova
- Corta frases de bastidor com cara de IA
- Traz embutida a skill humanizer, de Siqi Chen, para texto em inglês

## Como pedir

- "Escreve uma mensagem de LinkedIn para essa recrutadora"
- "Responde esse print"
- "Tira a cara de IA dessa mensagem"
- "Humanize this outreach email"

## Precisa de

**mensagens-por-canal:** Nada além do Claude ou outro agente.

**filtro-bastidor:** Nada além do Claude ou outro agente.

## Limites

**mensagens-por-canal:** Não envia nada por conta própria.

**filtro-bastidor:** O filtro é curto e em português. O humanizer é mais forte em inglês.

## Skills de outros autores, sem alteração

- [blader/humanizer](https://github.com/blader/humanizer), de Siqi Chen (blader) (MIT): humanizer

## Skills: use todas ou só uma

O plugin traz todas. Para instalar **só uma** (no Claude Code, Codex, Cursor e outros):

```
npx skills add felipeleaos/how-human-outreach-writer --skill mensagens-por-canal
```

No app do Claude, baixe o .zip da skill em [releases](https://github.com/felipeleaos/how-human-outreach-writer/releases). Uma skill avulsa vem sem os hooks do plugin.

| Skill | O que faz | Funciona sozinha |
|---|---|---|
| `mensagens-por-canal` | Escreve para WhatsApp, LinkedIn e e-mail | sim |
| `filtro-bastidor` | Tira a cara de IA em português | sim |
| `humanizer` | Tira a cara de IA em inglês (Siqi Chen) | sim |

## O que vem de terceiros e o que roda sozinho

| Ferramenta | Autor | Licença | Como entra | Plugin |
|---|---|---|---|---|
| [humanizer](https://github.com/blader/humanizer) | Siqi Chen (blader) | MIT | Embutida, sem alteração | how |

**Nada roda sozinho.**

`npx skills add` copia só as skills, sem hooks nem servidores.

Nomes citados para dizer o que é usado. Não há afiliação nem apoio dos autores.

## Estrutura

```
skills/    as skills, uma pasta cada
tools/     verificações do repositório
```

Se ajudou, uma estrela ajuda outras pessoas a encontrar.
