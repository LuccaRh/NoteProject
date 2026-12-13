---
tags: [noteproject, ia]
---
# lonzo — mapa

O `lonzo` é o serviço de IA: responde o chat chamando o modelo da Anthropic num [[Laço de ferramentas|laço de ferramentas]], e as ferramentas leem e escrevem notas pelo `ichiro`. Guarda as conversas, as configurações de cada pessoa e as skills publicadas. O app funciona inteiro sem ele. Conferido no código em 2026-12-12 (lonzo 0.21.0).

| | |
|---|---|
| código | `apps/lonzo/src/lonzo/`: `routers/` → `services/` → `clients/` (`IchiroClient`, `AnthropicClient`) e `repositories/`; o que é de todos em `core/` (`db`, `connections`, `user`, `lifespan`, `handlers`, `errors`, `cipher`) |
| stack | [[FastAPI]] async, SDK `anthropic` (`tool_runner` com stream), `httpx2` para o `ichiro`, [[SQLAlchemy]] async, Fernet (`cryptography`) |
| prompts | `base_rules.md` (o `system` de toda pergunta) e `create_workspace.md`, lidos pelo código |
| banco | `lonzo`: `conversations`, `messages`, `settings` (a chave cifrada), `skills` (as publicadas) |
| notas | nunca no banco do `ichiro`: pela API dele, com o mesmo `X-User-Id`, e o [[Row-Level Security\|RLS]] vale para a IA também |
| ferramentas | `search_notes`, `search_titles`, `list_folder`, `read_note`, `create_note`, `create_folder`, `edit_note`, `delete_note`, `load_skill` (`services/note_tools.py`) |

## Rotas

Todas atrás do `/api/chat` do [[Reverse proxy|Caddy]], com sessão.

| Rota | Faz |
|---|---|
| `POST /chat` | responde uma pergunta em [[Server-sent events\|SSE]], com as regras do workspace no bloco `<context>` |
| `GET /chat/conversations[?folder_id]`, `/{id}` | a lista de conversas; uma conversa com as mensagens |
| `POST /chat/workspaces` | cria o `.workspace/` de uma pasta a partir de uma descrição |
| `GET`/`POST /chat/skills` | as skills publicadas; publicar uma skill |
| `GET`/`POST /chat/workspaces/{folder_id}/skills` | as skills de um workspace; copiar uma publicada para ele |
| `GET`/`PUT /chat/settings`, `GET /chat/settings/models`, `DELETE /chat/settings/key` | configurações sem a chave; salvar; os modelos que a chave alcança; esquecer a chave |

## Páginas

| Página | Ideia |
|---|---|
| [[Chat com IA]] | resumo: o laço, o stream até o navegador e o histórico |
| [[Caminho de uma pergunta]] | passo a passo de uma pergunta, do navegador às notas mudadas, lado a lado com o Claude Code |
| [[Ferramentas e contexto da IA]] | as ferramentas, o `.workspace/`, skills, o bloco `<context>` e o [[Cache de prompt\|cache]] |
| [[Harness do lonzo]] | por que o que precisa acontecer sempre fica no código, e não no prompt |
| [[Chat com o workspace]] | onde mora cada peça e as tabelas das conversas |
| [[Workspace no app]] | regras, skills e scripts numa pasta `.workspace/`; criar um a partir de uma descrição |
| [[Chave da API por usuário]] | cada pessoa usa a própria chave da Anthropic, cifrada com Fernet |
