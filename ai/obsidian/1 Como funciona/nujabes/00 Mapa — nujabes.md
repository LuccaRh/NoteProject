---
tags: [noteproject, auth]
---
# nujabes — mapa

O `nujabes` é o serviço de login: confere email e senha, abre a [[Sessão de login|sessão]] e, a cada pedido, diz ao [[Reverse proxy|Caddy]] de quem é o [[Cookie|cookie]]. Senhas e sessões ficam num banco que `ichiro` e `lonzo` nem acessam. Conferido no código em 2026-12-12 (nujabes 0.2.0).

| | |
|---|---|
| código | `apps/nujabes/src/nujabes/`: `routers/auth.py` → `services/sessions.py` → `repositories/` (`users`, `sessions`) |
| stack | [[FastAPI]] síncrono, [[SQLAlchemy]] Core, `crypt()` do `pgcrypto` para a senha ([[Hash de senha]]) |
| banco | `nujabes`: `users` (email, hash da senha) e `sessions` (hash SHA-256 do token, dono, validade de 30 dias) |
| quem chama | o navegador em `/api/auth`, sem sessão; o Caddy em `/auth/session`, antes de cada pedido de notas ou chat ([[Forward auth\|forward auth]]) |
| cadastro | ainda não há: usuário entra com um `INSERT` direto no banco ([[Login no navegador]]) |

## Rotas

| Rota | Faz |
|---|---|
| `POST /auth/login` | confere a senha, cria a sessão e devolve o token num cookie `HttpOnly` |
| `GET /auth/session` | 200 com `X-User-Id` se o cookie é de uma sessão aberta; 401 se não |
| `POST /auth/logout` | apaga a sessão e manda o navegador esquecer o cookie |
| `GET /health` | o processo está de pé |

## Páginas

| Página | Ideia |
|---|---|
| [[Login e gateway]] | resumo: o `nujabes` + o Caddy como gateway, e o que faria diferente |
| [[Login no navegador]] | passo a passo de entrar, de cada pedido depois e de sair, com os limites |
