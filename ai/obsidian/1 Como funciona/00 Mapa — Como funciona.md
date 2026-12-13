---
tags: [noteproject, arquitetura]
---
# Como funciona — mapa

O que existe hoje no NoteProject, escrito a partir do código. Uma pasta por serviço do [[Docker Compose|compose]], cada uma aberta por um mapa com o que o serviço faz, a stack, o banco e as rotas; dele se desce às páginas de detalhe. O porquê das escolhas está em [[00 Mapa — Decisões|Decisões]]; o que vem, em [[00 Mapa — Plano|Plano]]; o que é cada peça, em [[00 Mapa — Conceitos|Conceitos]].

![[arquitetura-de-hoje.drawio.svg]]
*Hoje: tudo num [[Docker Compose|compose]]; o [[Reverse proxy|Caddy]] confere a sessão e roteia cada `/api/<prefixo>` para o serviço dono.*

## Serviços

| Pasta | Serviço | Faz | Páginas |
|---|---|---|---|
| `chimchar` | [[00 Mapa — chimchar\|chimchar]] | front: árvore, abas, editor, chat, configurações | [[Front — editor e UI]] |
| `caddy` | [[00 Mapa — caddy\|caddy]] | a única porta: [[TLS]], sessão e rota de cada `/api` | [[Login e gateway]] |
| `ichiro` | [[00 Mapa — ichiro\|ichiro]] | notas e pastas, árvore e busca | [[Serviço de notas]] |
| `lonzo` | [[00 Mapa — lonzo\|lonzo]] | chat com IA, workspaces, skills, chave por pessoa | [[Chat com IA]], [[Caminho de uma pergunta]], [[Ferramentas e contexto da IA]], [[Harness do lonzo]], [[Chat com o workspace]], [[Workspace no app]], [[Chave da API por usuário]] |
| `nujabes` | [[00 Mapa — nujabes\|nujabes]] | login e sessões | [[Login e gateway]], [[Login no navegador]] |
| `postgres` | [[00 Mapa — postgres\|postgres]] | um banco por serviço, dois usuários, [[Row-Level Security\|RLS]] | [[Isolamento por usuário]], [[Bancos dos serviços]] |

## De todos os serviços

| Página | Ideia |
|---|---|
| [[Visão geral do NoteProject]] | o que é, os serviços, a stack e as camadas do backend, de uma vez |
| [[Erros nos serviços]] | cada camada traduz o erro de baixo; o handler vira status; a chamada externa vem antes da transação |
| [[Criar um serviço Python]] | o roteiro de um serviço novo em `apps/`: uv, ruff e mypy, health, container, Caddy, banco e Alembic |
| [[Infra hoje e o plano na AWS]] | compose de dev, [[Dockerfile]], Caddy com [[TLS]] local; [[EC2]], [[Terraform]] e [[Backup\|backup]] no plano |
| [[Comandos do Docker no dev]] | o alias `dc` e os comandos de subir, apagar, psql e migrations |
| [[Testes, CI e qualidade]] | pytest com banco de verdade, savepoint por teste, mypy strict, um job de [[CI]] por serviço |

## Como usar

- Para relembrar tudo: [[Visão geral do NoteProject|visão geral]], depois o mapa de cada serviço na ordem do pedido: caddy → nujabes → ichiro → lonzo → postgres → chimchar.
- O jeito de trabalhar no repo (Claude Code, git, PRs empilhados) está em [[Desenvolvimento com Claude Code]].
