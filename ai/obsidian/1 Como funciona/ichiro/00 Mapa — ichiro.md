---
tags: [noteproject, servidor, dados]
---
# ichiro — mapa

O `ichiro` é o serviço das notas: guarda notas e pastas no [[Postgres]] e responde a árvore e a busca. É a fonte única das notas: o front e a IA passam por ele, nunca direto no banco. Conferido no código em 2026-12-12 (ichiro 0.19.0).

| | |
|---|---|
| código | `apps/ichiro/src/ichiro/`: `routers/` → `services/` → `repositories/`, erros em `handlers.py` ([[Erros nos serviços]]) |
| stack | [[FastAPI]] síncrono, [[SQLAlchemy]] Core, psycopg 3, Alembic |
| banco | `ichiro`, uma tabela só: `notes`, pasta e nota na mesma ([[Árvore no banco\|árvore]] por `parent_id`) |
| quem chama | o `chimchar` por `/api/notes` (pelo [[Reverse proxy\|Caddy]], com sessão) e o `lonzo` direto, pela [[Rede de containers\|rede do compose]] |
| usuário | o `X-User-Id` que o Caddy põe vai numa [[ContextVar]] e daí para a [[Transação\|transação]]; o [[Row-Level Security\|RLS]] filtra ([[Isolamento por usuário]]) |

## Rotas

| Rota | Faz |
|---|---|
| `GET /notes?parent_id=&title=` | os filhos de uma pasta (a raiz sem `parent_id`), filtrados pelo título se vier |
| `GET /notes/tree` | tudo abaixo de uma pasta, em qualquer nível, com o caminho de cada um |
| `GET /notes/by-path` | a nota num caminho de títulos (`a/b/c`) |
| `GET /notes/search`, `/notes/search-titles` | busca [[Busca full-text no Postgres\|full-text]] no corpo; `ILIKE` no título |
| `GET /notes/{id}`, `/{id}/path` | uma nota; a nota com o caminho de títulos desde a raiz |
| `GET /notes/{id}/above?path=a/b` | a nota num caminho dentro de cada pasta acima (as regras dos workspaces de cima, para o `lonzo`) |
| `POST /notes` | cria nota ou pasta |
| `PATCH /notes/{id}` | muda só o que veio: título, corpo ou pai (mover) |
| `DELETE /notes/{id}` | apaga a nota, ou a pasta com tudo dentro |
| `GET /health` | `SELECT 1` no banco |

## Páginas

| Página | Ideia |
|---|---|
| [[Serviço de notas]] | modelo de dados, CTE recursiva da árvore, busca e o caminho de um pedido até o banco |
| [[Erros nos serviços]] | cada camada traduz o erro de baixo; o handler vira status |
| [[Isolamento por usuário]] | o banco próprio, os dois usuários e o RLS |
