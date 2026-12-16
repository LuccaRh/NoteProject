---
tags: [noteproject, inicio]
---
# Início

O NoteProject é um app de notas em [[Markdown]] no navegador, com um chat de IA que lê e escreve nas notas. Tem dois fins: uso diário e aprender engenharia de sistemas (servidor, banco, auth, infra, sync).

![[arquitetura-de-hoje.drawio.svg]]
*Hoje: tudo num [[Docker Compose|compose]] em localhost; o [[Reverse proxy|Caddy]] confere a sessão e manda cada `/api/<prefixo>` ao serviço dono.*

## Onde parou (2026-12-12)

| Parte | Estado |
|---|---|
| serviços | `chimchar` 0.34.0 (front), `ichiro` 0.19.0 (notas), `lonzo` 0.21.0 (IA), `nujabes` 0.2.0 (login), `caddy`, `postgres` ([[Visão geral do NoteProject\|visão geral]]) |
| feito | M0 servidor, M2 login e [[CI]], quase toda a M1 (notas, pastas, busca); o chat de IA com workspace, skills, chave por usuário, temas, links entre notas |
| último PR mergeado | #215 (2026-11-09) |
| pilha aberta | PR #231 (`lonzo`: criar workspace em stream, #229) → PR #232 (`chimchar`: o pop-up lista todas as pastas, #230) |
| próximo | M3: o servidor na AWS, que fecha a v1 ([[Roadmap]]); arquivos das fontes em [[Plano do bbmetal\|bbmetal]], a refazer à mão |

> [!warning] Prazo
> A [[EC2]] `t4g.small` grátis vale até 31/12/2026 ([[Custo zero — créditos e free tier|custo zero]]). Depois disso a M3 sai dos créditos da AWS; conferir no console de billing.

## Quero lembrar de…

| Assunto | Começa em | Detalhe |
|---|---|---|
| o que é e como se divide | [[Visão geral do NoteProject]] | [[00 Mapa — Como funciona\|mapa de como funciona]] |
| notas, pastas e busca | [[00 Mapa — ichiro\|ichiro]] | [[Serviço de notas]], [[Erros nos serviços]] |
| quem vê o quê | [[00 Mapa — postgres\|postgres]] | [[Isolamento por usuário]], [[Bancos dos serviços]] |
| login | [[00 Mapa — nujabes\|nujabes]], [[00 Mapa — caddy\|caddy]] | [[Login e gateway]], [[Login no navegador]] |
| chat de IA | [[00 Mapa — lonzo\|lonzo]] | [[Chat com IA]], [[Caminho de uma pergunta]] |
| contexto, ferramentas e skills da IA | [[Ferramentas e contexto da IA]] | [[Harness do lonzo]], [[Workspace no app]] |
| front | [[00 Mapa — chimchar\|chimchar]] | [[Front — editor e UI]] |
| infra e dev | [[Infra hoje e o plano na AWS]] | [[Comandos do Docker no dev]], [[Testes, CI e qualidade]], [[Criar um serviço Python]] |
| por que é assim | [[00 Mapa — Decisões\|decisões]] | [[AWS ou infra própria]], [[Navegador]], [[Um repo ou vários]] |
| o que vem | [[Roadmap]] | [[00 Mapa — Plano\|mapa do plano]], [[Prioridade das features]] |
| um conceito (Postgres, TLS, SSE…) | [[00 Mapa — Conceitos\|conceitos]] | |
| como trabalhar no repo | [[Desenvolvimento com Claude Code]] | [[Regras de git]], [[Tarefas no GitHub]], [[Como usar]] |

## As pastas

| Pasta | Guarda |
|---|---|
| `1 Como funciona` | o que existe hoje, conferido no código: uma pasta por serviço, cada uma aberta pelo mapa dela |
| `2 Decisões` | as escolhas de arquitetura: opções, critério e o que faria mudar |
| `3 Plano` | ordem das etapas, planos de serviços e ideias de IA ainda não feitas |
| `Conceitos` | uma página por conceito, sem falar do projeto |
| `Workspace de IA` | regras do Claude Code, git e tarefas |
| `Arquivo` | retratos antigos (issues feitas, provas, plano de entrega); não se atualizam ([[00 Mapa — Arquivo\|mapa]]) |
