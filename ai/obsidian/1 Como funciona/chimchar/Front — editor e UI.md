---
tags: [noteproject, editor, ui, cliente-api]
---
# Front — editor e UI

O `chimchar` é o que se vê no navegador: árvore de pastas, abas de nota e de chat, o editor e as configurações. É TypeScript com Vite, sem framework de UI, e o editor é o [[CodeMirror|CodeMirror 6]]. Conferido no código em 2026-12-12 (chimchar 0.34.0, ~4900 linhas de TS em `apps/chimchar/src/`).

## Módulos

| Pasta / arquivo | Faz |
|---|---|
| `main.ts` | liga as peças: login, árvore, abas, busca (`Ctrl+O`), e recarrega árvore e nota quando a IA escreve |
| `editor.ts` | cria o [[CodeMirror]] com [[Markdown]], o modo de leitura (`readOnly` num `Compartment`) e o número de linha do tema nvim |
| `decorations/preview.ts` | live preview: títulos, tabela, bloco de código com cor; marcas escondidas fora do cursor |
| `decorations/found.ts` | pinta as palavras achadas pela busca |
| `tabs.ts` | abas: cada uma é uma nota, um chat ou a aba Skills |
| `notes/api.ts` | as chamadas a `/api/notes` (listar, árvore, buscar, abrir, criar, salvar, apagar) |
| `notes/tree.ts` | árvore de pastas; `.workspace` escondida por padrão |
| `notes/page.ts` | a nota aberta: salva sozinha 600 ms depois da última tecla e tenta de novo se falhar |
| `notes/search.ts` | busca por título e [[Busca full-text no Postgres\|full-text]], com escopo de pasta |
| `notes/links.ts` | `[[` lista as notas e grava `[Título](note:<uuid>)`; o clique abre a nota |
| `notes/reading.ts` | botão do modo de leitura, guardado no `localStorage` |
| `chat/` | aba de chat: conversa em [[Server-sent events\|SSE]] (`api.ts`), resposta em Markdown com KaTeX limpa pelo DOMPurify (`markdown.ts`), skill com `/` (`slash.ts`), pop-up "Create workspace" (`workspace-dialog.ts`) |
| `skills/` | aba Skills: as do workspace e as publicadas; adicionar copia |
| `settings/` | pop-up de configurações (chave da Anthropic, modelo, `thinking`, tema), salvo a cada mudança |
| `auth/` | pop-up de login e log out ([[Login no navegador]]) |
| `themes/` | oito temas: o padrão (Minimal dark) e sete em CSS (`data-theme` no `<html>`); o Liquid desenha um globo num `<canvas>` |

## Como fala com o back

- Toda chamada usa [[URL relativa]] (`/api/...`): o [[Reverse proxy|Caddy]] recebe na mesma origem, sem [[CORS]], e manda ao serviço dono ([[Login e gateway]]).
- O [[Cookie|cookie]] de sessão vai sozinho em todo pedido; o front nunca vê o id do usuário.
- Só online: sem servidor a página não abre ([[Navegador]]). Offline fica para o app desktop, com o [[O daemon notesd|daemon]] ([[Roadmap]]).

## O que ainda não tem

- Mover nota entre pastas (#6), campos e views (#7–#9).
- Chip de `[!duvida]` (#5), Mermaid (#37), menu de blocos (#33), edição por âncora (#32).
- Edição ao vivo entre abas: [[Yjs]] + [[WebSocket]] na M4.
