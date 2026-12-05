# Oboé plugin

**PT** · Conecta o seu agente ao [Oboé](https://oboe.gsouza.net) em um passo: o servidor MCP `oboe` e a skill `oboe`, que ensina o agente a escolher conta e workspace e a tratar erros. As credenciais dos seus apps ficam no Oboé; o plugin não guarda segredo nenhum e você entra por OAuth.

**EN** · Connects your agent to [Oboé](https://oboe.gsouza.net) in one step: the `oboe` MCP server plus the `oboe` skill, which teaches the agent how to pick an account and workspace and how to handle errors. Your app credentials stay in Oboé; the plugin stores no secret and you sign in with OAuth.

## Instalar / Install

| Cliente / Client | Comandos / Commands |
|---|---|
| Claude Code | `/plugin marketplace add PentatonicDev/oboe-agent-plugin`, depois `/plugin install oboe@oboe`, depois `/mcp` → oboe → Authenticate |
| Codex | `codex plugin marketplace add PentatonicDev/oboe-agent-plugin`, depois `codex plugin add oboe@oboe` (ou instale em `/plugins`) |
| Gemini CLI | `gemini extensions install https://github.com/PentatonicDev/oboe-agent-plugin`, depois `/mcp auth oboe` se o navegador não abrir |
| VS Code / Copilot, Cursor | plugin Agent Plugins: instale a partir do repositório git (`plugin.json` + `mcp.json` na raiz) |

Servidor MCP / MCP server: `https://oboe.gsouza.net/mcp` por padrão (Streamable HTTP, OAuth). / by default.

## Endereço do Oboé / Oboé address

**PT** · O endereço é uma configuração. O padrão é `https://oboe.gsouza.net`, então dar Enter já funciona. Informe só a origem, sem `/mcp` e sem barra no final.

**EN** · The address is a setting. The default is `https://oboe.gsouza.net`, so pressing Enter works. Give the origin only: no `/mcp`, no trailing slash.

| Cliente / Client | Pergunta / Prompt | Trocar depois / Change later |
|---|---|---|
| Claude Code | Pergunta ao habilitar o plugin (`userConfig` `oboe_url`) | `/config`, linha do plugin oboe |
| Gemini CLI | Pergunta na instalação (`settings`, variável `OBOE_URL`) | `gemini extensions config oboe` |
| Codex | Não pergunta: usa `https://oboe.gsouza.net/mcp` | `codex mcp add oboe --url <endereço>/mcp`, ou edite `[mcp_servers.oboe]` em `~/.codex/config.toml` |
| VS Code / Copilot, Cursor (Agent Plugins) | Não pergunta: o `mcp.json` portátil não tem variável | Adicione o servidor MCP à mão com a URL do seu Oboé (ou use a conexão pelo Oboé em Agentes) |

O Oboé do seu workspace mostra, em Agentes, os comandos já com o endereço certo.

## Conteúdo / Contents

`plugin.json` + `mcp.json` (Agent Plugins 1.0) · `.claude-plugin/` + `.mcp.json` (Claude Code) · `.agents/plugins/marketplace.json` (Codex) · `gemini-extension.json` (Gemini CLI) · `skills/oboe/SKILL.md`.

Este repositório é uma cópia publicada de `plugins/oboe/` do repositório privado do Oboé; não aceita edições diretas. / This repository is a published copy; direct edits are overwritten.
