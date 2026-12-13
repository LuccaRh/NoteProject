---
tags: [noteproject, dados]
---
# postgres — mapa

O `postgres` é um [[Postgres]] só, com um banco por serviço: `ichiro`, `lonzo` e `nujabes`. Cada serviço só faz SQL no seu, e cada banco tem dois [[Usuários do banco|usuários]]: o dono, que roda as [[Migration|migrations]], e o do app, que só lê e grava linhas sob o [[Row-Level Security|RLS]]. Conferido no código em 2026-12-12 (imagem `postgres:18`).

| | |
|---|---|
| bancos | `ichiro` (`notes`), `lonzo` (`conversations`, `messages`, `settings`, `skills`), `nujabes` (`users`, `sessions`) |
| criação | `postgres/init/create-<serviço>-database.sh`: cria os dois usuários e o banco, só na primeira subida (volume vazio) |
| tabelas | as migrations de cada serviço (Alembic em `apps/<serviço>/migrations/`), rodadas com o usuário dono |
| dado | no [[Volume do Docker\|volume]] `db`; `dc down -v` apaga tudo ([[Comandos do Docker no dev]]) |
| porta | 5432 só na loopback, para os testes e o `psql` do notebook |
| log | `log_statement=all`: todo SQL aparece em `dc logs postgres` |

## Páginas

| Página | Ideia |
|---|---|
| [[Isolamento por usuário]] | resumo: banco por serviço, dois usuários e o RLS com o usuário do pedido |
| [[Bancos dos serviços]] | a tabela de bancos, donos e variáveis, e o esquema de cada um |
| [[RLS ou filtro em cada consulta]] | a decisão de filtrar pelo RLS, e não com `WHERE` em cada consulta |
