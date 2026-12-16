---
tags: [noteproject, plano]
---
# Plano — mapa

O que o projeto ainda vai fazer: em que ordem, com que critério, e o desenho das peças que não existem. O que já existe está em [[00 Mapa — Como funciona|Como funciona]]; como cada mudança entra no git, em [[Regras de git]] e [[Tarefas no GitHub]].

## Ordem

| Página | Ideia |
|---|---|
| [[Objetivo do app]] | aprender > uso diário com IA > vários aparelhos > várias pessoas; v1 = ler notas no navegador, servidor na AWS |
| [[Roadmap]] | navegador → app desktop → celular; M0–M2 feitos, M3 AWS é o próximo, M4 edição ao vivo |
| [[Prioridade das features]] | as ideias de [[Features]] numa fila só, por urgência: risco, v1, uso diário |
| [[Melhorias possíveis]] | o que já funciona e pode ficar mais barato, rápido ou limpo |
| [[Features]] | caixa de entrada das ideias, sem ordem (fica só na máquina, fora do git) |

## Servidor e infra

| Página | Ideia |
|---|---|
| [[Trilha de infra]] | os conceitos de infra na ordem em que a M3 pede cada um |
| [[Infra — deploy e operação]] | o que precisa existir para o servidor rodar fora do notebook: domínio, HTTPS, deploy, backup, alarme |
| [[Rede do servidor]] | as duas URLs (api e sync), as portas e o caminho de um pedido dentro da [[EC2]] |
| [[Plano do bbmetal]] | arquivos das fontes: serviço `bbmetal`, tabela `files`, bytes no [[S3]] por URL assinada; refazer à mão |
| [[Pastas, campos e views]] | organizar = escolher onde criar a nota; campos e views ainda faltam (#7–#9) |

## Sync e app desktop

| Página | Ideia |
|---|---|
| [[Back — daemon e servidor]] | o servidor sincroniza (M4); no desktop, o [[O daemon notesd\|`notesd`]] é dono do [[SQLite]] local |
| [[O daemon notesd]] | desenho do [[Daemon\|daemon]] do app desktop: camadas, rotas, busca |

## Ideias de IA

Peças de IA além do chat que já existe, todas ⏳. A regra de base continua: o app funciona inteiro sem IA.

| Página | Ideia |
|---|---|
| [[Edição por âncora]] | a IA nunca reescreve a nota; propõe uma operação presa a um trecho |
| [[Fila de pedidos]] | marcar e pedir a resposta no editor, sem ir ao terminal |
| [[Marcar dúvida]] | selecionar + `Ctrl+D`; vira um callout que o Obsidian também lê |
| [[Blocos padronizados]] | a IA preenche moldes; o código escreve o Markdown |
| [[Figuras geradas]] | a IA escreve a receita (YAML, script); o servidor gera a imagem |
| [[Classificar a nota pelo tema]] | o tema vem de uma lista fechada, para saber que card carregar |
| [[Fontes de dados]] | repo, PDF ou dados viram notas por jobs pequenos |
| [[MCP — a IA como cliente do daemon]] | o Claude Code chama funções do [[O daemon notesd\|daemon]] em vez de ler arquivos |
| [[Sem Claude Code — provedores]] | o que funciona sem IA, com modelo local, com API e com Claude Code |
| [[Gastar poucos tokens]] | as decisões acima, vistas pelo gasto |
