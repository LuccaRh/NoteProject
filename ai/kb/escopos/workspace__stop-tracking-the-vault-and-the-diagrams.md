---
id: workspace/stop-tracking-the-vault-and-the-diagrams
nome: Tirar o vault e os desenhos do git
areas: [workspace]
---
## Pedido (o que a branch entrega; cada item verificável)
1. Vault e desenhos saem do git e vão para `local/`, ignorada inteira, com os arquivos no disco.
2. O que serve às notas (sync, gerador de desenhos, `/nota`, `/diagrama`, `/duvida`, `/lacunas`,
   `/aprender`, `/destrinchar`, lints W02 e W10) vai junto e segue funcionando na máquina.
3. Skill nova nasce fora do git; só `/commit`, `/escrita` e `/tarefa` ficam rastreadas.

## Contexto (pode tocar só o mínimo para o Pedido funcionar)
- O resto do workspace de IA (`.claude/`, ferramentas, cards, escopos) continua no git.
- `docs/images/` fica: são as imagens do README.

## Fora
- Reescrever o histórico para apagar os arquivos dos commits antigos.
