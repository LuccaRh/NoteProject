---
tags: [noteproject, editor, ui]
---
# chimchar — mapa

O `chimchar` é o front: a página que o navegador abre, com a árvore de pastas, as abas de nota e de chat, o editor e as configurações. Não guarda nada: toda nota vem do `ichiro` e toda resposta da IA do `lonzo`, pelo [[Reverse proxy|Caddy]]. Conferido no código em 2026-12-12 (chimchar 0.34.0).

| | |
|---|---|
| código | `apps/chimchar/src/`: `main.ts` liga as peças; uma pasta por assunto (`notes/`, `chat/`, `skills/`, `settings/`, `auth/`, `themes/`, `decorations/`) |
| stack | TypeScript + Vite, sem framework de UI; editor [[CodeMirror\|CodeMirror 6]]; marked, DOMPurify e KaTeX nas respostas do chat |
| no dev | o [[Servidor de desenvolvimento\|servidor do Vite]] na 5173, dentro do compose; só o Caddy chega nele |
| em produção | o [[Build do front\|build]] (`dist/`) servido pelo Caddy (⏳ #47, na M3) |
| fala com | `/api/notes`, `/api/chat` e `/api/auth`, sempre por [[URL relativa]] e com o cookie de sessão |

## O que se vê

- Árvore de pastas com `.workspace` escondida; abas de nota, chat e Skills.
- Editor com live preview (títulos, tabelas, código), links entre notas com `[[`, modo de leitura e salvamento sozinho.
- Busca por título e por texto com `Ctrl+O`.
- Chat com stream, Markdown e LaTeX, skill com `/` e a linha de status da ferramenta em uso.
- Oito temas e o pop-up de configurações (chave, modelo, `thinking`).

## Páginas

| Página | Ideia |
|---|---|
| [[Front — editor e UI]] | os módulos de `src/` um a um, como fala com o back e o que ainda falta |
