---
tags: [noteproject, arquitetura]
---
# Decisões — mapa

As escolhas de arquitetura, cada uma com as opções lado a lado, o critério, a escolha e o que faria mudar de ideia. O resultado de cada uma está em [[00 Mapa — Como funciona|Como funciona]] (o que já existe) ou em [[00 Mapa — Plano|Plano]] (o que vem).

| Página | Escolha |
|---|---|
| [[Navegador]] | o primeiro cliente é o navegador, só online, com [[UI otimista]]; offline fica para o app desktop |
| [[Um repo ou vários]] | monorepo: `apps/<serviço>/` e a infra no mesmo repo |
| [[RLS ou filtro em cada consulta]] | cada usuário só vê as próprias linhas pela *policy* do [[Row-Level Security\|RLS]], sem `WHERE` em cada consulta |
| [[AWS ou infra própria]] | AWS por fora ([[EC2]], [[S3]], [[IAM]], [[Terraform]]), [[Docker Compose\|compose]] por dentro (Caddy, Postgres, [[Backup\|backup]]) |
| [[Custo zero — créditos e free tier]] | créditos da AWS + `t4g.small` grátis até 31/12/2026 + domínio do GitHub pack |
| [[Marcador no texto, conteúdo fora]] | o texto da nota guarda um marcador curto; figura, desenho e dúvida moram fora |

Decisões menores, de código, ficam nas regras do `CLAUDE.md` (camadas do backend, transação no service, um banco por serviço) e aparecem explicadas em [[Visão geral do NoteProject]] e [[Isolamento por usuário]].
