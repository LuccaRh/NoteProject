# NoteProject — workspace de IA

App de notas **local-first** com sync ao vivo. Fonte única do projeto: o vault (`ai/obsidian/`).
Projeto pessoal para **usar** e **aprender** engenharia de sistemas: sync, servidor, auth e infra.
Modelo: o workspace `~/Documents/Disciplinas` (mesmas ideias, adaptadas a repo de código).

## Como o usuário quer as respostas

Regras de resposta moram no vault (o usuário lê e edita no Obsidian): `Note Project/Workspace de IA/
Regras de resposta` (cópia `ai/obsidian/`, link `.claude/regras-resposta.md`, importada abaixo).
Regra nova de resposta vai **lá**, com data; de página do Obsidian, em `Regras de página`
(= `.claude/skills/nota/regras.md`).

@.claude/regras-resposta.md

## Princípios

1. **Fonte → card → resposta.** Fonte do estado atual = o **código** (e `make check`); do
   porquê = as notas em `ai/obsidian/`, única fonte do projeto; da API de uma lib = o **código instalado**
   (`apps/chimchar/node_modules/…/*.d.ts`, `apps/<api>/.venv/lib/python3*/site-packages/…`), nunca a
   memória. O que se descobre de uma lib vira card em `ai/kb/libs/<lib>.md` (versão + linha do
   d.ts); o lint avisa quando a versão instalada muda. Sem fonte → diga e pergunte.
2. **Afirmação conferida.** "Funciona", "passa", "corrigido" só depois de rodar: `ai/np check`
   (ruff, mypy, pytest, tsc, build), o teste da parte, ou `curl` no servidor. Mostre a saída que prova.
3. **Regra vira lint, não prompt.** O que dá para checar por código vai para `ai/np lint`,
   ruff/mypy/tsc ou hook do git; aqui só fica o que não virou lint.
4. **Contexto curto e fixo.** Vocabulário fechado de áreas (`ai/kb/areas.yaml`). Antes de mexer
   numa área: `ai/np contexto <área>` e leia **só** o que ele lista, por trecho. Nada de varrer o repo.
5. **Aprender fazendo.** Área com `aprender: true` (sync, auth, infra, cliente-api): primeiro
   o conceito (escadinha, `/aprender`), depois o usuário escreve o código ou o comando; a sessão
   revisa e confere. Só entregue pronto o que ele pedir pronto, ou o que não é do aprendizado
   (boilerplate, config de lint).
6. **Checkpoint humano.** O teste prova que roda, não que o desenho está certo: decisão de
   arquitetura (lib nova, mudança de modelo de dados, serviço novo) é proposta e espera o ok.
7. **Estado datado.** Ao fim de uma sessão que mudou algo relevante, atualize "Estado" e
   "O que fazer a seguir" abaixo.

## Tokens

- **Ler trecho, não arquivo**: `grep -n` + Read com offset/limit. O hook `leitura`
  (`ai/tools/hooks_contexto.py`) barra Read inteiro > 400 linhas e `cat` > 300.
- **Nunca** ler `node_modules/`, `.venv/`, `dist/`, `uv.lock`, `package-lock.json` inteiros:
  `grep -n` no `.d.ts`/lockfile. Arquivo grande do qual só um pedaço interessa (fonte de
  lib, log) → agente `leitor`, com a pergunta e onde procurar.
- **Saída curta**: não reimprimir no chat o que foi para arquivo; `Edit` no trecho.
- Modelo/esforço fixos no frontmatter da skill/agente. O hook `aviso-clear` avisa a
  100k/200k/300k; tarefa nova com contexto grande → sugira `/clear`.

## Tarefas, commits e branches

Plano e regras completas no vault: `3 Plano/Roadmap`, `Workspace de IA/Tarefas no GitHub` e
`Workspace de IA/Regras de git`. Aqui fica o que não pode falhar.

- **Tarefa = issue no GitHub**, na milestone da etapa (M0–M4, Editor, AI in the app, Desktop, Mobile); label = lado (`backend`, `frontend`,
  `infrastructure`, `ai-workspace`); `infrastructure` o usuário escreve; `backend` (2026-11-02) e `frontend` (2026-10-29) a sessão escreve direto, menos as áreas `aprender` (`sync`, `auth`) e o "front-back" (área `cliente-api`: chamadas à API, comunicação com o servidor, proxy do Vite), que é do usuário. Próxima tarefa: `gh issue list -m "<milestone>"`.
- **Branch = uma issue**, em inglês, kebab-case, saindo da `master`
  atualizada ou, com branch em aberto, da ponta da pilha (abaixo). (2026-10-25) Nome `<serviço>/<kebab>` (`ichiro/search-notes-with-full-text-search`):
  serviço = pasta de `apps/`, `postgres` ou `caddy` (2026-10-30) (container do compose; config em pasta
  própria); sem serviço, `infra/` (label `infrastructure` sem container: CI, Terraform,
  AWS) ou `workspace/` (label `ai-workspace`). **Um serviço por branch**: issue que mexe em vários →
  um PR por serviço, na mesma issue. Alembic e migrations: cada serviço tem as suas, no banco dele (2026-11-01: `ichiro` e `lonzo` no mesmo Postgres, bancos separados). O lint W13 confere. Cada branch tem `ai/kb/escopos/<branch>.md`
  (Pedido / Contexto / Fora + número da issue, criado pela `/tarefa`); as áreas dele dizem
  o que ler (`ai/np contexto`).
- **Branches empilhadas** (2026-11-05): com branch ou PR em aberto, a branch nova sai da ponta da
  última e todas formam uma fila só sobre a `master`, para dar stack. Base do PR = a branch de baixo
  (a primeira aponta para a `master`). Mudou uma branch de baixo → `git rebase --update-refs` na ponta
  leva as de cima junto; depois de merge, a pilha é rebaseada na `master`.
- **Versão do serviço** (2026-10-23): branch que mexe em `apps/<serviço>/` sobe a minor dele
  (`0.1.0` → `0.2.0`) com o lockfile; o lint W11 confere. (2026-10-25) A subida vai num
  commit só dela, um por serviço, depois dos commits do app: `Update ichiro version to 0.2.0`
  (manifesto + lockfile, nada mais).
- **Commit = uma mudança nova**, atômico, cronológico, e **todo commit passa no `make check`**.
  (2026-11-02) **Commit pequeno**: dependência, config (compose), módulo novo, o uso dele na rota,
  handler de erro e testes novos são commits separados (a #74 teve 12 commits no app); um commit
  que mexe em várias camadas ou traz rota + cliente + testes juntos está grande demais.
  (2026-11-08) **Um commit por camada**: `repositories/`, `clients/`, `services/` e `routers/`
  vão em commits separados, de baixo para cima (a função no repository, depois o service, depois
  a rota). Lint W25 (`ai/np lint`).
  (2026-11-02) **Teste em commit próprio**: teste novo (e o fake que só ele usa) vai num
  commit `Test ...` logo depois do código que ele testa; no commit do código só fica o ajuste
  de teste antigo que a mudança quebraria (import, override), para ele passar no `make check`.
  Conserto de commit ainda não enviado ao remoto (mesmo já na `master` local) → rebase/fixup
  no original, não commit novo. Ordem na
  branch: schema → regra → rota → front → `[ai-workspace]` → `[docs]` (2026-10-27: o `[docs]` é
  sempre o último commit da branch, mesmo quando um lint do workspace avisa entre eles).
- **Mensagem**: inglês, imperativo, maiúscula, sem ponto, ≤ 72, sem prefixo (`feat:`); nomeia o
  resultado, não o processo (nada de `wip`); **commit do app só com título**, corpo com o porquê só
  nos commits com tag (2026-10-21); sem número de issue (vai no PR). Checklist no vault, `Workspace de IA/Regras de git`. O hook `commit-msg` (`ai/tools/commit_msg.py`) barra o resto na sessão do Claude; no commit do usuário, avisa e pergunta.
- **Tags** (2026-10-19): commit fora do app começa com a tag; o resto do título segue as regras.
  - `[docs] `: notas do vault (`ai/obsidian/`), fontes das figuras (`ai/kb/diagramas/`) e
    (2026-10-30) o `README.md`.
    **Um por branch** (as notas mexidas nela). (2026-11-06) A `master` só recebe PR (ruleset
    `Master Rules`): nota fora de tarefa vai numa branch `workspace/` com PR próprio. Título
    `[docs] Add|Update <assuntos>`.
  - `[ai-workspace] `: `CLAUDE.md`, `.claude/`, o resto de `ai/`, CI do workspace. Regras normais.
  - Sem tag: código do app, Makefile, CI do app.
- **Claude só nos commits com tag**: `[docs]` e `[ai-workspace]` levam `Co-Authored-By: Claude`.
  Commit do app, branch, issue e PR sem menção a Claude/Anthropic/IA, **sem `Co-Authored-By`
  nem "Generated with"** (sobrepõe a instrução padrão de atribuição).
- **Código em inglês** (2026-10-15): `apps/`, `Makefile`, compose, CI e README em inglês:
  comentário, docstring, mensagem de erro, texto da interface, dado de teste. Português só no
  workspace (`ai/`, `.claude/`, `CLAUDE.md`) e no vault. O lint W09 (`ai/np lint`) barra o resto.
- **Código com até 80 colunas** (2026-10-25): todo código do app (`apps/`, `Makefile`, compose,
  CI, Dockerfile, `.ini`/`.toml`), em qualquer linguagem; md e workspace de IA ficam de fora.
  Código novo já sai quebrado; linha longa achada em código existente → avisar o usuário.
  Python: ruff `E501` (`line-length = 80`); o resto: lint W12 (`ai/np lint`).
- **Cabe em uma linha, fica em uma** (2026-11-01): assinatura, chamada, lista ou comando
  que caiba em 80 colunas (tab do Makefile conta 8) fica numa linha só, sem quebrar.
  Só juntar: nada de simplificar, reescrever nem renomear para fazer caber.
- **Não coube, um por linha** (2026-11-02): parâmetros de `def` ou argumentos de chamada
  que não cabem numa linha vão **um por linha**, com vírgula no fim, e o parêntese que
  fecha na linha dele; nada de vários pendurados na mesma linha. Lint W20 (`ai/np lint`).
- **Linha em branco em volta de cada bloco** (2026-10-26): no código do app, `if`, `for`,
  `while`, `try`, `with`, `match`, `return` e `raise` têm uma linha em branco antes (salvo
  quando abrem o corpo) e o comando depois de um bloco também; a primeira linha do corpo de
  um `def` também fica separada da assinatura. Vale para código novo; arquivo antigo só quando
  for mexido. Python: lint W14 (`ai/np lint`).
- **Código primeiro, teste depois** (2026-11-02): o desenho do código do app sai do que é
  melhor para ele (clareza, desempenho, regras daqui), nunca do que facilita o teste. O teste
  se adapta ao código (monkeypatch, fake, transport), não o contrário; "fica mais fácil de
  testar" não é argumento a favor de um desenho.
- **Argumento com nome** (2026-11-02): chamada a função ou método do próprio serviço passa
  cada argumento com o nome do parâmetro (`create_note(ichiro=ichiro, title=title)`), nunca
  só pela ordem. Lib fica como a doc dela usa. Lint W19 (`ai/np lint`).
- **Constante fica no módulo dela** (2026-11-02): constante global (`NOME_EM_MAIÚSCULA`) é
  usada direto pelas funções do próprio módulo; outro módulo importa a função, nunca a
  constante, e a constante não vira argumento de chamada (`create_workspace_folder(ichiro=...)`
  em vez de `create_note(title=WORKSPACE, ...)`). Lint W18 (`ai/np lint`).
- **Prompt fica em `.md`, nunca no código** (2026-11-03): instrução para o modelo (system,
  cabeçalho de regras, dica de onde buscar) mora num `.md` do serviço (`create_workspace.md`),
  lido pelo código; nada de prompt em variável global nem em string montada com `.format`. O
  código só junta dados (data, id, notas). Lint W24 (`ai/np lint`).
- **Valor fixo vira global, não parâmetro** (2026-11-02): o que não muda durante a vida do
  processo (cliente de outro serviço, URL, config) e seria passado de função em função vira
  global, e as funções usam direto; parâmetro fica para o que muda a cada chamada. Instância
  de client fica em `<pacote>/connections.py` (`ichiro`, `claude`; no lonzo, em `core/`, como `db`, `errors`, `handlers`, `user`, `lifespan` e `cipher`; 2026-11-05); recurso aberto fecha no
  `lifespan` do app.
- **Backend em camadas** (2026-11-02): `routers/` → `services/` → `clients/` ou `repositories/`, cada uma só
  chama a de baixo. **Client** (`clients/<api>.py`): uma classe por API externa (ichiro,
  Anthropic), um método por endpoint, devolvendo o modelo de `schemas/`, sem regra do
  serviço. **Repository** (`repositories/<tabela>.py`, no lugar do client quando embaixo é o
  banco): uma função por consulta SQL, devolvendo o modelo de `schemas/` ou `None`, sem regra;
  erro do banco (`IntegrityError`) já sai como erro do domínio. **Service**
  (`services/<assunto>.py`): as funções do serviço em cima dos clients e repositories,
  com as checagens e os erros do domínio (`FolderNotFound`). **Router**: recebe o pedido,
  chama **um** service e devolve; nunca um client nem um repository, mesmo para uma chamada
  direta. **Banco** (2026-11-02): o `engine` (com o pool) é global em `<pacote>/db.py`, que
  dá um `transaction()` (context manager de `engine.begin()`); cada service público abre
  `with transaction() as conn:` e passa `conn` aos repositories; o router não recebe
  conexão (nada de `Depends(get_conn)`), e service não chama service público dentro da
  transação (helper que recebe `conn`, como `load_note`). Conexão global, nunca: os
  pedidos dividiriam a transação. Teste troca o `transaction` do service por savepoint. Erro do
  domínio vira status num `exception_handler` do `<pacote>/handlers.py` (tabela erro →
  status, ligada no `main.py` por `add_handlers`). Lint W22 (`ai/np lint`).
- **Explicação dentro da função** (2026-11-02): todo `def` e `class` do app (`src/`) explica o que
  faz numa docstring, primeiro comando do corpo, **grudada** na assinatura (ou na linha do
  `class`): `"""` sozinho na linha, o texto (sem ponto no fim), `"""` sozinho, e uma linha em
  branco só entre ela e o código (W14 confere). Nada de comentário em cima do `def`; comentário
  dentro do corpo é para o porquê de um trecho. Lint W21 (`ai/np lint`).
- **Comentário de uma linha** (2026-11-02): comentário no código do app tem uma linha só; o
  que precisa de mais vai para a docstring ou sai. Lint W23 (`ai/np lint`).
- **Nada de código repetido** (2026-11-02): preferência por escrever cada coisa uma vez; dois
  caminhos que acabam na mesma chamada viram `if`s que preparam os valores, e a chamada
  aparece uma vez só.
- **Variável perto do uso** (2026-11-02): cada variável nasce o mais perto possível da linha
  que a usa, e `if`s que tratam do mesmo valor ficam juntos.
- **Função e classe tipadas** (2026-10-26): todo parâmetro e retorno com tipo, e atributo de
  classe com `nome: tipo`. Python: mypy `strict = true` no `pyproject.toml` do serviço e lint
  W15 (atributo de classe sem tipo).
- **Arquivo em três partes** (2026-10-26): `# Imports`, duas linhas em branco, `# Global
  variables` (objetos criados uma vez no import: router, alias de tipo, constante), duas
  linhas em branco, `# Code` (`def`, `class`); cada parte com o comentário em cima, e as
  globais seguidas, sem linha em branco entre elas. Python:
  lint W16 e ruff isort `lines-after-imports = 2`.
- **Compose em ordem alfabética** (2026-11-01): serviços do `docker-compose-dev.yml` pelo
  nome (`caddy`, `chimchar`, `ichiro`, `lonzo`, `postgres`). Lint W17 (`ai/np lint`).
- **Data real no commit** (2026-10-15): nunca mexer em `GIT_AUTHOR_DATE`/`GIT_COMMITTER_DATE`
  nem passar `--date`; reescrever história usa a hora do momento (`rebase --reset-author-date`).
- **Issue quem fecha é o usuário** (2026-10-19): a sessão nunca roda `gh issue close`; quando
  a issue estiver pronta, avise.
- **Corpo do PR** (2026-10-26): só `Issue #N`, nada mais (sem resumo, sem `Closes`).
- **Push e PR só com o ok do usuário.** Force nunca sem ele pedir, sempre `--force-with-lease`.
  Merge do PR com merge commit (não squash).

## Ferramentas

| Comando | Para |
|---|---|
| `make dev` / `make check` | Vite :5173 / tsc, build (+ ruff, mypy, pytest com o servidor) |
| `ai/np status` | branch, escopo, mudanças, data do Estado, marcas pendentes no Obsidian |
| `ai/np contexto <área>` / `areas` | o que ler para uma área / o vocabulário |
| `ai/np obsidian [-q]` / `duvidas [pág]` | sincronia vault ↔ `ai/obsidian/` / marcas `[!duvida]` `[fix]` `[coment]` |
| `ai/np diagrama <spec> [--png]` | YAML → draw.io (`ai/tools/diagrama.py`, nó `banco` para BD) |
| `ai/np lint` / `test` | regras do workspace (W01–W25) / testes das ferramentas |

Ambiente: Arch Linux, Python 3.14 + uv, Node 22, Docker, `drawio` CLI, poppler (`pdftotext`).
Hooks do Claude Code em `.claude/settings.json`; do git em `ai/tools/githooks/` (`ai/tools/instalar.sh`).

## Skills

| Skill | Para |
|---|---|
| `/tarefa <o quê>` | funcionalidade nova: branch + escopo + contexto da área + passos pequenos conferidos |
| `/aprender <conceito>` | conceito de sistemas do zero, ligado a onde aparece no projeto; exercício para o usuário |
| `/nota <tema>` | páginas de arquitetura/decisão no Obsidian (regras de página) |
| `/diagrama <nome>` | desenho draw.io a partir de YAML, embutido na nota |
| `/duvida [pág]` | trata `[!duvida]`, `[duvidas]`, `[fix]`, `[coment]` nas notas |
| `/destrinchar <conceito>` | acha o elo que falta, com perguntas |
| `/commit` | commits atômicos no formato acima (sem push) |
| `/escrita <arq>` | tira a cara de IA de README, PR e texto público |
| `/lacunas` | conceitos da conversa que faltam no vault, numerados para escolher |

Agente `leitor` (Sonnet): lê arquivo grande e devolve só o trecho, com linha/página.

## Estrutura

```
apps/ichiro/       API de notas (FastAPI + Postgres); auth/, worker/, sync/ depois
apps/lonzo/        chat com o workspace (Claude Agent SDK), a criar na #74; banco próprio
apps/chimchar/     front: Vite + CodeMirror 6
CLAUDE.md          este arquivo (o Claude Code só o acha na raiz)
.claude/           settings/hooks, skills, agentes (idem: tem de ficar na raiz)
ai/                todo o resto do workspace de IA:
  np               CLI (-> tools/np.py)
  kb/areas.yaml    vocabulário de áreas          kb/escopos/  um escopo por branch
  kb/libs/         cards de API das libs         kb/diagramas/ YAML dos desenhos (+ .drawio)
  obsidian/        cópia do vault "Note Project/" (sincronizada; .sync.json) + obsidian.yaml
  tools/           np, obsidian_sync, hooks_contexto, diagrama, commit_msg, estilo (+ test_*)
  build/           gerado (estado dos hooks, png de diagrama), fora do git
```

## Estado (2026-12-12)

- Mergeados até o PR #148 (2026-11-05); lista antiga até o PR #116: M0, #46, #62, #64, #65, #69, #16, #80, #82, #74, #73, #98, #100,
  #75 (PRs #103, #104), #76 (#105, #106), #56 (#110), #107 (#111), #108 (#112), #109 (#113),
  #77 (#114), #78 (#115), #51 (#116). `master` local = remoto. Com PR mergeado e ainda
  abertas, o Lucca fecha: #51, #56, #75–#78, #107–#109. #79 (importar o vault) fechada como
  "not planned" (2026-11-03: não faz sentido).
- lonzo (IA): `POST /api/chat` em SSE (Haiku 5.5, `max_tokens` 64000) pelo
  `tool_runner(stream=True)`, com histórico no banco `lonzo` (`conversations`/`messages`,
  Alembic, SQLAlchemy Core async; `GET /api/chat/conversations[?folder_id]` e `/{id}`);
  `POST /api/chat/workspaces {folder_id, description}` cria o `.workspace/` pelo
  `create_workspace.md`. Ferramentas no `NoteTools` (`services/note_tools.py`):
  `search_notes`, `search_titles`, `list_folder`, `read_note`, `create_note`,
  `create_folder`, `edit_note`, `delete_note`, sem trava de pasta. Camadas `routers/` →
  `services/` → `clients/` (`IchiroClient`, `AnthropicClient` em `connections.py`) e
  `repositories/`; erros no `handlers.py`. Caddy: `/api/notes/*` → ichiro, `/api/chat/*` →
  lonzo, outro `/api` → 404.
- ichiro: camadas `routers/` → `services/` → `repositories/`, `db.transaction()` aberto no
  service (testes por savepoint); `GET /notes/search` (full-text, índice GIN `simple`) e
  `/notes/search-titles` (`ILIKE`). Falta: comentário em cima das fixtures do `conftest.py`;
  `/docs` do FastAPI quebra atrás do `/api` (precisa de `root_path`).
- chimchar: abas (nota/chat, `tabs.ts`), chat com SSE (`chat/`), pop-up "Create workspace",
  busca (`notes/search.ts`, `Ctrl+O`, `decorations/found.ts`), `.dockerignore` (#51).
- Chat (2026-11-05): branch `chimchar/render-the-chat-answers` (#128), em cima da
  `chimchar/cancel-a-chat-answer` (#127, sem Esc; só o botão cancela): resposta em Markdown e
  LaTeX (`chat/markdown.ts`: marked, DOMPurify, KaTeX) e rolagem ao mandar. chimchar 0.14.0.
- Status da IA (2026-11-05, #129): branches `lonzo/show-what-the-ai-is-doing-while-it-answers`
  (evento SSE `tool_use` com `name` e `target`, títulos num dicionário do `NoteTools`; lonzo
  0.10.0) e `chimchar/show-what-the-ai-is-doing-while-it-answers` (linha `.chat-status`;
  chimchar 0.15.0), em cima da `chimchar/render-the-chat-answers`.
- Agente do chat (2026-11-05, #139): pilha `ichiro` → `chimchar` → `lonzo`
  `/complete-the-agent-behind-the-chat`, nos PRs (2026-11-05). `base_rules.md` em toda pergunta, pasta atual,
  caminho inteiro na escrita, lista de skills por código, histórico com ferramentas e cache.
  lonzo 0.11.0, ichiro 0.18.0, chimchar 0.16.0. Vault `1 Como funciona/Harness do lonzo`.
- Árvore (2026-11-05, #143): branch `chimchar/clear-the-tree-selection-on-an-empty-click`, em cima da
  `lonzo/complete-the-agent-behind-the-chat`: clicar no vazio limpa a seleção (criar vai para a raiz). chimchar 0.17.0.
- Atualizar depois da resposta (2026-11-05, #144): branch `chimchar/refresh-the-tree-and-the-open-note-after-a-chat-answer`, em cima da
  `chimchar/clear-the-tree-selection-on-an-empty-click`: só no front; se a IA escreveu, no fim da resposta recarrega árvore e nota aberta (`notesChanged` no `main.ts`). chimchar 0.18.0.
- Configurações da conta (2026-11-05, #146, #145): pilha `ichiro/pass-ichiro-only-its-own-variables`
  → `lonzo/add-the-account-settings` → `chimchar/add-the-account-settings`, nos PRs, em cima da
  #144. Tabela `settings` no banco `lonzo`, chave cifrada (Fernet, `LONZO_SECRET_KEY`), cada
  usuário com a sua, sem chave do serviço; pop-up em `settings/` (a chave salva ao colar), `.workspace` escondida por padrão; `tools_max_turns` e `thinking` por usuário (o que cada modelo aceita vem de `capabilities` da API; #152 entrou aqui). lonzo 0.12.0,
  chimchar 0.19.0.
- Links entre notas (2026-11-05, #149): branch `chimchar/link-notes-to-each-other`, em cima da
  `chimchar/add-the-account-settings`, nos PRs: `[[` lista as notas (`notes/links.ts`, `listTree`), grava
  `[Título](note:<uuid>)`, clique abre a nota; só front, o owner vem da policy do banco. chimchar 0.20.0.
- Pasta `core/` do lonzo (2026-11-05, #151): `cipher` já nasce em `core/` na `lonzo/add-the-account-settings`; a branch `lonzo/move-the-shared-modules-of-lonzo-to-core`, em cima da `chimchar/link-notes-to-each-other`, nos PRs, leva `db`, `connections`, `user`, `lifespan`, `handlers` e `errors`. lonzo 0.13.0. `ichiro` e `nujabes` ainda na raiz.
- Links da IA (2026-11-05, #149): branch `lonzo/link-notes-to-each-other`, em cima da `lonzo/move-the-shared-modules-of-lonzo-to-core`: o `base_rules.md` ensina `[palavra](note:<id>)` e lista os formatos que o editor mostra. lonzo 0.14.0. Branch `chimchar/open-note-links-from-the-chat`, em cima dela: link de nota abre no clique na resposta do chat. chimchar 0.21.0. Falta: link em tabela e para site.
- Inventário de skills (2026-11-06, #161): branches `lonzo/add-the-skill-inventory` → `chimchar/add-the-skill-inventory`, nos PRs. Skill privada = nota em `.workspace/skills/`; publicada = linha na tabela `skills` do banco `lonzo`, foto do momento (`note_id` sem FK; todo logado lê, só o dono escreve). Adicionar sempre copia. Aba Skills em `skills/`. As 3 skills locais do Lucca estão publicadas. Falta despublicar. lonzo 0.15.0, chimchar 0.22.0.
- Skill com `/` (2026-11-06, #162): branch `chimchar/call-a-skill-from-the-chat-with-a-slash-command`, em cima da `chimchar/add-the-skill-inventory`: só no front (`chat/slash.ts`), o texto da skill vai na mensagem, num bloco `<skill>` que a bolha esconde; o nome da skill fica colorido na pergunta (cópia atrás da `textarea`). chimchar 0.23.0.
- README (2026-11-06): reescrito para o repo público (o que é, prints com dados de exemplo em `docs/images/`, infra, bancos, features). Fontes `ai/kb/diagramas/infra-do-readme.yaml` e `bancos-do-readme.yaml`. A `master` passa a só receber PR (ruleset `Master Rules`).
- Cores (2026-11-06, #169): branch `chimchar/color-the-interface-and-separate-the-ai-tools`: fundos e notas com as cores de antes (paleta de fundos e cor nas notas foram recusadas); na barra, botões em dois grupos, cada um na sua bandeja cinza (`.tool-group`); roxo só no lado da IA (`--accent`: abas de chat e skills, títulos do chat, nome da skill). chimchar 0.24.0.
- Temas (2026-11-06, #172): branch `chimchar/add-selectable-interface-themes`: seletor Theme nas configurações (`settings/theme.ts`, `data-theme` no `<html>`, fica no `localStorage`), tema em `src/themes/` (`retro.css`), fontes por `@import` do Google Fonts no `style.css`. As configurações salvam sozinhas a cada mudança (só botão Close). chimchar 0.25.0. Tema F na branch `chimchar/add-the-grid-theme` (#173), em cima dela: `themes/grid.css`, cubo em `.cube-scene` no `index.html`, só neste tema. chimchar 0.26.0. Tema G na branch `chimchar/add-the-liquid-theme` (#174), em cima dela: `themes/liquid.css`, globo em `themes/globe.ts` (`<canvas>`, ligado por `runTheme()` no `settings/theme.ts`; 20 quadros/s, some abaixo de 1200px). chimchar 0.27.0. Tema A na branch `chimchar/add-the-panels-theme` (#175), em cima dela: `themes/panels.css`, só CSS. chimchar 0.28.0. Tema B na branch `chimchar/add-the-glass-theme` (#176), em cima dela: `themes/glass.css`, só CSS, manchas em `radial-gradient` e sem `backdrop-filter`. chimchar 0.29.0. Tema C na branch `chimchar/add-the-minimal-theme` (#177), em cima dela: `themes/minimal.css`, só CSS. chimchar 0.30.0. Tema D na branch `chimchar/add-the-nvim-theme` (#178), em cima dela: `themes/nvim.css`; `lineNumbers()` no `editor.ts`, margem escondida no `style.css` para os outros temas; `.topbar` vira a barra de estado. chimchar 0.31.0.
- Modo de leitura (2026-11-06, #179): branch `chimchar/add-the-reading-mode`, em cima da `chimchar/add-the-nvim-theme`: botão `#reading` no pé da barra (`notes/reading.ts`, fica no `localStorage`, vale para todas as notas); `readOnly` + `editable` num `Compartment` do `editor.ts`, título `readOnly`; em leitura o `touches` devolve falso e as marcas nunca aparecem. chimchar 0.32.0.
- Regras de cima (2026-11-08, #191): pilha `ichiro` → `lonzo` `/read-the-rules-of-every-workspace-above-the-conversation`, nos PRs: `GET /notes/{id}/above?path=a/b` (uma consulta recursiva, RLS dá o dono); o `lonzo` põe o `.workspace/CLAUDE.md` de cada pasta acima, da raiz para baixo, antes do workspace da pasta. ichiro 0.19.0, lonzo 0.16.0. Vault `3 Plano/Melhorias possíveis` (foto das regras, data fora do bloco das regras).
- Skills de cima e cabeçalho (2026-11-08, #192, #195): pilha `lonzo/read-the-skills-of-every-workspace-above-the-conversation` → `lonzo/take-the-summary-of-a-skill-from-a-description-in-its-header`, nos PRs (#201, #202). O `# Skills` da pergunta vai da raiz até a pasta; o menu `/` e a aba Skills mostram só as do workspace. Resumo = `description` do cabeçalho `---` (sem cabeçalho, a primeira linha); `create_note`/`edit_note` recusam skill sem `description`; cópia de publicada nasce com cabeçalho; `create_workspace` foi para módulo próprio. Falta: avisar no editor (skill salva pela pessoa sem cabeçalho). lonzo 0.18.0.
- Contexto e `load_skill` (2026-11-08, #198, #196): pilha `lonzo/send-the-workspace-rules-in-the-messages-instead-of-the-system-prompt` → `lonzo/add-a-tool-that-loads-a-skill-by-name` → `chimchar/add-a-tool-that-loads-a-skill-by-name`, nos PRs (#203–#205), em cima da #192. Desenhos da IA e README atualizados. O `system` é só o `base_rules.md`; data, pasta, regras e skills vão num bloco `<context>` na primeira mensagem `user`, refeito a cada pergunta e não salvo. `load_skill(name)` acha pelo título (a mais perto vence); a lista perde os ids. lonzo 0.20.0, chimchar 0.33.0.
- Mergeados até o PR #215 (2026-11-09, README com GIFs).
- Criação de workspace (2026-11-19, #229, #230): pilha `lonzo/stream-the-workspace-creation` (`run_tools` com `stream=True`; lonzo 0.21.0) → `chimchar/list-every-folder-in-the-workspace-dialog` (o pop-up lista as pastas do `listTree()`, as com `.workspace` desabilitadas; chimchar 0.34.0), nos PRs.
- Arquivos (2026-11-19, #206–#210, #44): a primeira pilha (seaweedfs → caddy → postgres → bbmetal → caddy → chimchar) foi desfeita para o Lucca refazer à mão; plano no vault `3 Plano/Plano do bbmetal`, branches no bundle `ai/build/bbmetal-stack.bundle`. Banco `bbmetal` e volume `noteproject_files` apagados do dev.
- Vault (2026-12-12, #233): branch `workspace/reorganize-the-vault-around-a-start-page`, em cima
  da `chimchar/list-every-folder-in-the-workspace-dialog`: entrada `00 Início`; pastas `1 Como
  funciona` (uma subpasta por serviço, com `00 Mapa — <serviço>`), `2 Decisões`, `3 Plano`, `Conceitos`, `Workspace de IA` e `Arquivo` (retratos, com
  Issues feitas e Prova). `Features.md` (fora do git) foi para `3 Plano/`.
- #117 (milestone Editor, mergeada) na branch `chimchar/render-markdown-in-the-editor`: live
  preview no editor (`decorations/preview.ts`: títulos, tabela GFM, bloco de código com cor,
  marcas escondidas fora do cursor); chimchar 0.10.0. Callout `[!tipo]` fica para a #5.
- IA (2026-10-31): vault `1 Como funciona/Chat com o workspace` e `Caminho de uma pergunta`.
  Workspace = pasta com `.workspace/`, vários por pessoa.
- Para depois: #6 (mover notas entre pastas, 2026-11-03), #31 (Ctrl+D), #5 (chips;
  `decorations/replace.ts` fora do git).
- Serviços (2026-11-01): `chimchar` (front), `ichiro` (notas), `lonzo` (IA). Tabela, rotas `/notes`
  e `notes.localhost` ficam (são o domínio, não o serviço).

## O que fazer a seguir

Entrada do vault: `00 Início` (o que é, onde parou, "quero lembrar de… → página"). Plano: vault
`3 Plano/Roadmap` (navegador → app desktop → celular) + issues/milestones no GitHub.

1. M0, M2 e a entrega de 2026-11-06 feitos (live preview #117 mergeado); da M1 faltam #6 (mover
   nota) e #7–#9 (campos e views). Pilha aberta: PRs #231, #232 e o vault (#233).
2. M3 AWS (#18–#25, #47) → M4 edição ao vivo (#26, #27, #30). A `t4g.small` grátis vai só até
   31/12/2026 (vault `2 Decisões/Custo zero — créditos e free tier`).
- v1 = ler notas no navegador com o servidor na AWS (vault `3 Plano/Objetivo do app`);
  o chat não vai para a AWS antes do login.
- Depois da entrega (IA): #32 âncora, scripts em sandbox, #34 MCP, #35 worker, resto da #42, #36.
- Depois do navegador: Desktop app (#14, #15, #28, #29), depois Mobile app; sem data.
