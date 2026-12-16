---
tags: [noteproject, infra]
---
# caddy — mapa

O `caddy` é a única porta do app: o [[Reverse proxy|reverse proxy]] na frente de todos os serviços. Termina o [[TLS]], pergunta ao `nujabes` se o pedido tem sessão e manda cada `/api/<recurso>` ao serviço dono; o resto vai ao front. Conferido no código em 2026-12-12 (`caddy/Caddyfile`, imagem `caddy:2.11`).

| | |
|---|---|
| config | `caddy/Caddyfile`, montado no container; editar e reiniciar, sem build |
| portas | 80 e 443 só na loopback do notebook (`127.0.0.1`); os outros serviços não publicam porta ([[Rede de containers]]) |
| certificado | `tls internal`: a [[CA]] local do Caddy, guardada no [[Volume do Docker\|volume]] `caddy_data`; o navegador confia nela uma vez |
| endereço | `https://notes.localhost` (`*.localhost` já aponta para o próprio notebook) |

## Rotas

| Caminho | Vai para | Sessão |
|---|---|---|
| `/api/auth/*` | `nujabes:8000/auth/*` | não (é onde se entra) |
| `/api/notes/*` | `ichiro:8000/notes/*` | sim |
| `/api/chat/*` | `lonzo:8000/chat/*` | sim |
| outro `/api/*` | 404, nunca o front | — |
| o resto | `chimchar:5173` (Vite) | — |

- O `/api` sai antes de repassar (`uri strip_prefix /api`): as rotas dos serviços não têm o prefixo.
- O prefixo nomeia o recurso, não o serviço: o front chama `/api/notes` sem saber que é o `ichiro`.
- "Sim" é o [[Forward auth|forward auth]] (`import logged_in`): o Caddy chama `nujabes:8000/auth/session` com o cookie; 401 volta ao navegador como está; 200 traz o `X-User-Id`, que substitui qualquer um vindo do navegador e segue para o serviço.

## Páginas

| Página | Ideia |
|---|---|
| [[Login e gateway]] | o Caddy como gateway, junto do `nujabes` |
| [[Infra hoje e o plano na AWS]] | o compose de dev em volta, e o Caddy com Let's Encrypt na [[EC2]] (⏳ M3) |
