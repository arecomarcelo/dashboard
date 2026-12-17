**27/10/2025**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***
  

### **15:25 - Commit Inicial**

- Criação da App **DashBoard** (**Sistema de Gestão de Dashboard**)

### **15:39 - Commit 01**

- Ajuste **requirements.txt**

### **17:05 - Commit 02**

- Implementado:
    - Painel de **Informações de Atualização**
    - **Imagens** dos **Dashboards Reais**

**28/10/2025**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***
  

### **16:43 - Commit 03**

- Implementada atualização da **Meta** no **Módulo ⚙️ Gerenciar Dashboards**

**03/11/2025**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***
  

### **10:21 - Commit 04**

- Implementada **Exibição Real Dasboads**

### **13:09 - Commit 05**

- Correção **Exibição Fotos Vendedores**

### **13:35 - Commit 06**

- Ajuste **Background Cards

**18/11/2025**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***
  

### **10:03 - Commit 07**

- Ajuste Novo Modelo **RPA_Atualizacao**

**27/11/2025**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***
  

### **15:05 - Commit 08**

- Ajustes:
    - Totalização do **Valor Total** considerando:
        - Vendedores (Tabela)
        - Situação, exceto: **Cancelada (sem financeiro)**  e **'Não considerar - Excluidos'**

**19/01/2026**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***
  

### **13:39 - Commit 09**

- Implementado **Painel Mensagem Dinâmica**


### **10:10 - Commit 10**

- **Painel Mensagem Dinâmica**:
    - Ajuste **Tamanho do Fonte**

**26/01/2026**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***
  

### **14:00 - Commit 11**

- Ajuste **Gravação Mensagem Automática** no Modelo **Dashboard_Config**

**12/02/2026**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***
  

### **09:53 - Commit 12**

- Inserção Novos Vendedores: **André** e **João Victor**

**18/02/2026**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***
  

### **14:49 - Commit 13**

- Painel **Configurações**:
    - Atualização de **Nome Curto** e **Percentual Meta**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***
  
**19/02/2026**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***

### **14:59 - Commit 14**

- Ajustes Layout **Painel Ranking Vendedores**

### **15:10 - Commit 15**

- Ajustes Layout **Painel Ranking Vendedores** Fonte e Cores

**17/04/2026**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***

### **15:22 - Commit 16**

- Remoção de **usuario** e **senha** Hardcode

### **15:25 - Commit 17**

- Correção de **usuario** e **senha** Hardcode

**08/05/2026**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***

### **15:50 - Commit 18**

- Ajuste: **Altura dos painéis para evitar sobreposição do footer em TVs**

**11/05/2026**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***

### **09:14 - Commit 19**

- Ajuste **Modelos Alteração Tipo de Campos**

**17/07/2026**

- #### ***Instalar requirements.txt***
  
- #### Verificado: ***Executar formata.py***

### **11:29 - Commit 20**

- Correção dos Erros **Recorrentes ao Ajuste das Tabelas Vendas e VendasProdutos**
    - Causa: colunas **Data**, **PrazoEntrega**, **ID_Gestao** e **Venda_ID** alteradas no banco de `varchar` para `date`/`bigint`, mas os models Django ainda declaravam `CharField` — o parsing manual de string de data (`.strip()`/`.split("/")`) quebrava silenciosamente e descartava todas as vendas do período, zerando o dashboard
    - `dashboard/models.py`: campos `Vendas.data`/`prazoentrega` → `DateField`, `Vendas.id_gestao`/`VendaProdutos.venda_id` → `BigIntegerField`, novas colunas `Origem` (Vendas) e `CodigoExpedicao` (VendaProdutos) adicionadas
    - `dashboard/panels.py`: filtro de período reescrito para comparar objetos `date` nativos, sem parsing manual de string
    - Testado via `streamlit run app.py --server.port 8001` — 4 painéis validados no navegador com dados reais (48 vendas no período)

### **11:32 - Commit 21**

- Formatação **Black/Isort** de `dashboard/models.py` (sem alteração de lógica)

**27/07/2026**

### **13:45 - Commit 22**

- Ajuste de nome **SGD → DashBoard** (skill `ajustar-nome-app`, escopo Completo):
    - Referências internas (código, comentários, docstrings, títulos, templates) e documentação (`documentacao/*.md`) atualizadas de "SGD" para "DashBoard" — histórico (`Historico.md`) preservado onde descreve fatos/comandos literais de sessões passadas
    - `documentacao/Planejamento_SGD.md` renomeado para `documentacao/Planejamento_DashBoard.md`
    - `stack.yml`: rótulos Traefik (`routers.dashboard`/`services.dashboard`) e imagem `ghcr.io/arecomarcelo/dashboard:latest`
    - `scripts/deploy_local.sh`: `VPS_APP_DIR`, `IMAGE` e comandos de deploy/logs atualizados para `dashboard`
    - Repositório GitHub renomeado: `arecomarcelo/sgd` → `arecomarcelo/dashboard` (remote `origin` local atualizado)
    - Pasta local movida: `/media/areco/Backup/Oficial/Projetos/sgd` → `/media/areco/Backup/Oficial/Projetos/nova-estrutura/dashboard` (venv recriada do zero; `manage.py check` OK)
    - Memória Claude Code migrada para o novo path-hash (`~/.claude/projects/-media-areco-Backup-Oficial-Projetos-nova-estrutura-dashboard/memory/`)
    - Banco de dados: sem alteração (conecta direto no banco legado `sga`, schema `public`, sem `DB_SCHEMA` dedicado)
    - Efetivada a troca da stack Docker Swarm de produção (`sgd` → `dashboard`) na VPS — domínio/vhost OpenLiteSpeed (`dashboard.oficialsport.com.br`) não mudaram, já nasceram com o nome novo
    - Streamlit Community Cloud: app legado paralelo ("sgd") excluído (mesmo tratamento já dado ao SGR) — produção real já é 100% Docker Swarm

### **13:57 - Commit 23**

- Follow-up do ajuste de nome SGD → DashBoard: confirmação da migração de produção
    - VPS: `git remote` do clone em `/home/deploy/apps/` atualizado para `arecomarcelo/dashboard`, `git pull` trazendo o `stack.yml` já ajustado
    - `docker stack rm sgd` → `mv /home/deploy/apps/sgd /home/deploy/apps/dashboard` → `docker stack deploy -c stack.yml dashboard --with-registry-auth`
    - Validado: `dashboard_web` 1/1 saudável, `https://dashboard.oficialsport.com.br` responde 200 com dados reais (Ranking de Vendedores validado visualmente no navegador)

### **14:04 - Commit 24**

- Limpeza final do ajuste de nome SGD → DashBoard: pacote de container órfão `ghcr.io/arecomarcelo/sgd` excluído do GHCR (`gh api -X DELETE /user/packages/container/sgd`), confirmado via 404 na consulta seguinte

### **15:35 - Commit 25**

- Novo Dashboard **Resumo Dia** (`dashboard/panels.py`, `pages/01_🎬_Slideshow.py`):
    - Título "Resumo - <dia atual>", card **Vendas** com o total vendido hoje
    - Painel **Vendedores**: cards no estilo do Ranking de Vendedores (foto + valor), só quem vendeu hoje, centralizados numa faixa reservada com altura pelo conteúdo
    - Painel **Produtos**: cards padronizados no mesmo tamanho dos de Vendedor (170px), só os produtos vendidos hoje, fixos em 5 por linha (até 2 linhas)
    - Layout com altura fixa (720px, não `100vh`) para não ficar coberto pelo rodapé fixo do slideshow em janelas menores que uma TV real
    - Reaproveitado `VENDEDORES_TABELA`, `get_vendedor_foto()` e `get_gradient()` (antes duplicados dentro de `render_ranking_vendedores`/`render_ranking_produtos`) como funções/constante de módulo
    - Registro `Dashboard`/`Dashboard_Config` "Resumo Dia" inserido no banco (`Ativo=True`, `Ordem=6`) — sequências de ID das duas tabelas corrigidas antes (estavam dessincronizadas, apontando pra `id=1` já existente)
    - Testado localmente (script standalone temporário, sem tocar a stack de produção) e depois no slideshow real (`localhost:8001`) com dados reais de vendas do dia

### **15:35 - Commit 26**

- `formata.py`: removida a limpeza de tela (`clear_screen()`) que rodava no meio do `predeploy.sh` e apagava avisos do Mypy antes do resumo final. `predeploy.sh`/`deploy_local.sh` já fazem `clear` uma única vez no início — comportamento mantido, só a limpeza extra do meio foi removida (import `os` órfão também removido)

### **15:48 - Commit 27**

- `scripts/deploy_local.sh`: removida a ressalva desatualizada "(depende do DNS já ter sido provisionado)" da mensagem final de sucesso — domínio já está provisionado e validado em produção há tempo

### **16:25 - Commit 28**

- `scripts/deploy_local.sh`: adicionado bloco de notificação `POST /api/v1/deploy/` ao InfraFlow após o deploy bem-sucedido na VPS, replicando o padrão já usado pelas apps do ambiente hauxtech (HireFlow, InfraFlow, CoreFlow Stock, TimeFlow, StreamKeeper).
- Autenticação via `Bearer $OFICIAL_DEPLOY_TOKEN` (nova variável, reaproveita o token do Ambiente "Oficial Sport" / `vps_oficial_sport_hostinger`, já usado pelo agente `monitor-vps` na Hostinger — configurada no `~/.zshrc`).
- `nome_app` enviado: `dashboard` — alinhado com a chave usada em `DOCKER_APPS` do `monitor-vps` (`/opt/vps-report/config.py`), para a correlação deploy→erros funcionar corretamente.
- Falha na notificação nunca bloqueia o deploy (curl não-fatal).

Realizado em Note_Casa via Claude Code.

### **17/08/2026 - Primeira Auditoria de Qualidade/Segurança — 1 CRÍTICA + 6 achados**

App nunca tinha sido auditada (sem `Auditoria de Fidelidade.md`). Escopo adaptado
(Qualidade de Código + Segurança, sem comparação a legado — DashBoard importa do SGR,
não do `sga` monólito).

**Achado CRÍTICO real, confirmado ao vivo:** tela "Gerenciar" (`/Gerenciar`) — edita
Meta de Vendas, Vendedores, Mensagem e Ordem/Duração — respondia `200` publicamente
sem login nenhum. **Decisão do usuário: "Deixe como está"** — risco aceito
conscientemente, nenhuma autenticação implementada.

**6 achados corrigidos nesta sessão** (ver `documentacao/Auditoria de Fidelidade.md`
para o detalhamento completo de cada um):
1. 4 `except:` genéricos em `panels.py` (engoliam erros, caíam pra R$ 0,00 silencioso)
   → exceções específicas + log via `erro_logger`. `LOGGING` adicionado a
   `app/settings.py` (`admin_logger`/`erro_logger`, mesmo padrão do ecossistema).
2. Zero testes automatizados → 12 testes novos em `dashboard/tests.py` (funções
   puras de `panels.py` + `dashboard/services.py::registrar_log`).
3. CRUD sem Log Duplo → `dashboard/models.py` ganhou o model `Log` (tabela real do
   legado `sga`); `dashboard/services.py` criado com `registrar_log()`; as 6
   gravações de `pages/02_⚙️_Gerenciar.py` passam a logar (usuário fixo "Dashboard
   (sem autenticação)", já que não há login — mesmo achado da CRÍTICA #1).
4. `datetime.now()` sem timezone (2 pontos) → `timezone.localdate()`.
5. `DEBUG = True` fixo + `ALLOWED_HOSTS = []` → lidos de `.env`, default seguro
   (`False`/`localhost,127.0.0.1`). Confirmado que produção não tinha essas
   variáveis — o novo default seguro já se aplica no próximo deploy.
6. `dashboard/views.py`/`urls.py` (nunca servidos em produção, só Streamlit roda) →
   comentário explicativo adicionado, sem remoção (decisão de manter por ora).

**Validação:** `manage.py check` limpo em todas as etapas. Testes novos não
executados a partir do Note_Oficial — `.env` local aponta direto pro Postgres nativo
de produção e a autenticação falhou desta rede (limitação pré-existente, ver
`.claude/memory/rotacao_senha_legado_ago2026.md`). Compatibilidade do model `Log`
novo validada via `INSERT`/`ROLLBACK` direto no Postgres da VPS (SSH).

**Arquivos alterados/criados:** `app/settings.py`, `dashboard/models.py`,
`dashboard/panels.py`, `dashboard/services.py` (novo), `dashboard/tests.py`,
`dashboard/urls.py`, `pages/02_⚙️_Gerenciar.py`, `.env.example`, `logs/.gitkeep`,
`documentacao/Auditoria de Fidelidade.md` (novo).

Realizado em Note_Oficial via Claude Code.

### **17/08/2026 - Remove código morto do slideshow Django/JS (item 7 revisitado)**

Usuário pediu para investigar a fundo se `views.py`/`urls.py`/`slideshow.html`
eram mesmo inúteis. Confirmado que sim, e por um motivo mais forte do que "nunca
servido": `git log` mostra que nasceram no mesmo commit inicial que o Streamlit
(não foi uma fase anterior descontinuada depois), o `Dockerfile` nunca, em nenhum
commit já feito, rodou outra coisa além de `streamlit run app.py`, e mesmo se
ativado manualmente o `slideshow.html` só mostra cards genéricos (Nome/Descrição)
— sem nenhuma ciência de Vendas/Ranking/Meta/fotos, que hoje são implementados só
em `panels.py` (Streamlit). Nada mais no ecossistema consome `/api/config/`.

**Removidos:** `dashboard/views.py`, `dashboard/urls.py`,
`dashboard/templates/dashboard/slideshow.html` (+ diretório `templates/` vazio),
`include("dashboard.urls")` em `app/urls.py`. `dashboard/admin.py` (Django Admin,
11 models) **mantido** — achado diferente, nunca superado por nada.

**Validação:** `manage.py check` limpo; suíte completa revalidada, **14/14 OK**
(rodou localmente desta vez, sem o problema de conectividade da sessão anterior).

Realizado em Note_Oficial via Claude Code.

### **20:56 - Commit 29**

- Configurada a sincronização de memórias entre máquinas via git hooks (mesmo padrão do `cadastros`):
    - `.githooks/pre-commit`: copia as memórias locais para `.claude/memory/` e as inclui no commit
    - `.githooks/post-merge` / `.githooks/post-checkout`: restauram as memórias do repositório após `git pull`/checkout
    - `scripts/claude-sync-push.sh` / `scripts/claude-sync-pull.sh`: scripts de sincronização usados pelos hooks
    - Hooks e scripts versionados como executáveis (100755), evitando a falha de propagação vista em outros projetos
- `.gitignore`: excluídos os arquivos locais de configuração (`.claude/settings.local.json`, `.claude/*.json`, `.claude/commands/`), mantendo `.claude/memory/` rastreado
- `.claude/memory/`: índice inicial com a memória sobre o funcionamento da sincronização

Realizado em Note_Casa via Claude Code.

### **21:06 - Commit 30**

- Ambiente local configurado na Note_Casa (sem alteração de código da aplicação):
    - `.env` local com as mesmas chaves de produção e valores locais — banco `sga_backup` (espelho do `sga`) no container `sga_db_local` (`localhost:5440`); arquivo fora do git
    - Aliases `rodar-dashboard`, `predeploy-dashboard` e `deploy-dashboard` repontados do caminho antigo `Oficial-Antigos/sgd` para `~/Projetos/Oficial/dashboard`
    - Clone Produção → Local dos dados das 12 tabelas da aplicação, sem alterar estrutura, views ou tabelas de outras apps; contagens idênticas às de produção
- `documentacao/Historico.md`: registro da interação
- `.claude/memory/`: nova memória com a configuração do ambiente local e o procedimento de clone
- % Desenvolvido mantido em 100% (36/36)

Realizado em Note_Casa via Claude Code.

### **11:20 - Commit 31**

- `stack.yml`: limite de memória (`deploy.resources.limits.memory`) em `web` (256 MiB).
- Fase 6 da auditoria Hostinger, onda 2: limite = pico de 7 dias × 1,5, em múltiplos de 64 MiB, com piso de 256 MiB (web/Celery) e 128 MiB (Redis/beat). Picos recalculados em 08/10/2026 no Prometheus (cAdvisor, passo de 1 min). É um teto contra consumo descontrolado no host compartilhado, não uma reserva.
- A onda 1 (estoque, relatorios, comex, rpa, financeiro) foi aprovada pelas verificações C1/C2/C3: pico máximo de 72,1% do limite e 0 OOM em 24 h.

Realizado em Note_Oficial via Claude Code.

### **13:40 - Commit 32**

- `stack.yml`: removidos os labels `traefik.*` do `web` (e os comentários sobre o TLS do Traefik) — o stack Traefik foi removido da VPS em 06/10/2026 (auditoria Hostinger, decisão D4) e os labels não tinham mais efeito.
- A rede `traefik_public` foi mantida e documentada no `stack.yml`: o monitor-oficial checa o `/health` das apps pela rede interna do Swarm (`http://<stack>_web:<porta>/health`), e dashboard e relatorios só são alcançáveis por ela.
- Sem deploy dedicado: a mudança entra em produção no próximo deploy da app (labels inertes, sem efeito funcional).

Realizado em Note_Oficial via Claude Code.

### **14:32 - Commit — Migração do DashBoard para o oficial_db (etapa 28, branch `migracao-oficial-db`)**

- `dashboard/models.py`: `Dashboard`, `Dashboard_Config` e `Dashboard_Log` passam a `managed=True` no schema `dashboard`; `Vendas`, `VendaProdutos`, `Vendedores`, `VendasSituacao` e `VendaConfiguracao` viram espelhos de `vendas.*` (app dona: vendas); `Produtos` de `compartilhado."Produtos"`; `Log` de `compartilhado."Log"` (`Modulo`, `Data` timestamptz, `Detalhes` JSON); `RPA`/`RPA_Atualizacao` substituídos por `ControleAtualizacao` (`rpa."ControleAtualizacao"`).
- `dashboard/migrations/`: 0001–0004 da época do legado substituídas por uma `0001_initial` que cria só as 3 tabelas do schema `dashboard` (autorizado pelo usuário).
- `pages/01_🎬_Slideshow.py`: última atualização do RPA de Vendas (7) por `fim`, exibida em horário local.
- `dashboard/services.py`: `registrar_log` grava `Modulo=dashboard` (sem `Hora`).
- `dashboard/admin.py`: admin somente leitura do controle de atualização no lugar dos de `RPA`/`RPA_Atualizacao`.
- `app/settings.py`: `search_path` via `DB_SCHEMA` (padrão `dashboard`).
- `stack.yml`: rede `oficial_db_net`, sem `extra_hosts`; `entrypoint.sh`: `migrate dashboard`; `.env.example`: `oficial_db` e `DB_SCHEMA`.
- Validação local contra o `oficial_db`: 14 testes OK; Slideshow e Gerenciar via `AppTest` sem exceção; Meta salva pela tela e restaurada.
- Publicação só no corte coordenado da Onda 3 (etapa 32), após a carga única da configuração (`multi-aplicacao/scripts/carga_configuracao_dashboard.sh`).
- Realizado em Note_Oficial via Claude Code.

### **15:40 - Commit — Corte da Onda 3: DashBoard em produção sobre o oficial_db**

- Merge do branch `migracao-oficial-db` (`c2b2ed5`) e deploy às 15:11; `migrate dashboard` criou o schema próprio em produção.
- Banco: role `dashboard_user` (dona do schema `dashboard`; leitura de `vendas.*`, `rpa."ControleAtualizacao"` e `compartilhado."Produtos"`; SELECT/UPDATE em `Vendedores`/`VendaConfiguracao`; SELECT/INSERT em `compartilhado."Log"`). `.env` da VPS com `DB_*` do `oficial_db` e `DB_SCHEMA=dashboard`; backup `.env.bak-pre-corte-20261008-1510`.
- Carga única do legado: 6 painéis, 6 configs, 12 vendedores, Meta (`multi-aplicacao/scripts/carga_configuracao_dashboard.sh`).
- Smoke test em produção OK (conexão, dados, painéis, rodapé, health 200). Rollback: `.env` de backup + imagem `sha256:82188bf7…`.
- Realizado em Note_Oficial via Claude Code.

## 14/10/2026

### **14:24 - Commit — Vendedor renomeado: Diney → Valdiney Scalabrini**
- `dashboard/panels.py`: `VENDEDORES_TABELA` passa a usar "Valdiney Scalabrini" (foto 5). O Gestão Click renomeou o vendedor (mesmo `vendedor_id` 1015571, conferido na API em 14/10/2026) e devolve o nome atual em todas as vendas; o cadastro `vendas."Vendedores"` é corrigido pela migration `0006` do app Vendas. Sem esta troca, ele ficaria sem foto no ranking e no resumo do dia.
- Realizado em Note_Oficial via Claude Code.

## 15/10/2026

### **08:35 - Commit — Remove resíduos do legado sga (etapa 33 da migração RPA)**
- `app/settings.py`: defaults do banco trocados de `sga`/`postgres`/host vazio para `oficial_db`/`dashboard_user`/`localhost` (produção sempre usa o `.env`).
- `scripts/deploy_local.sh`, `scripts/rodar-aplicacao.sh`, `scripts/predeploy.sh` e `dashboard/tests.py`: comentários e docstring descrevem o `oficial_db` (schema `dashboard` + leitura qualificada), não mais o `sga`.
- Fora do git: `.env` local passa a usar o `oficial_db` local com a nova role `dashboard_user` (mesmos privilégios de produção); o `.env.bak-pre-corte` da VPS, com a credencial do legado, foi apagado.
- Realizado em Note_Oficial via Claude Code.

## 04/11/2026

### **14:24 - Commit — Ranking e Resumo do Dia pelo "Exibir no Ranking" e produtos centralizados**
- `dashboard/panels.py`: novo `get_vendedores_ranking()` lê `vendas."Vendedores" WHERE "ExibirRanking"` (mesmo critério do `relatorios`), com nome curto, % de meta e foto do banco. Se faltar foto no banco, usa a de `imagens/fotos/` e, sem nenhuma, as iniciais. Usa SQL direto, sem alterar o model `managed=False` (regra 08).
- Ranking de Vendedores e cards de Vendedores do Resumo do Dia passam a usar esse cadastro no lugar da lista fixa `VENDEDORES_TABELA`, que fica só como fallback de foto. Totais e metas continuam somando todas as vendas.
- Resumo do Dia: produtos centralizados (flex com quebra, até 5 por linha, no lugar do grid de 5 colunas fixas); card de vendedor alargado (100→130px, celular 80→110px) e valor sem quebra de linha.
- Validação: 14 testes OK, `makemigrations --check` sem alterações, screenshots a 1600px e 400px.
- Realizado em Note_Oficial via Claude Code.

### **14:10 - Commit — Memória do Ranking pelo "Exibir no Ranking"**
- `.claude/memory/`: nova memória `vendedores-exibir-ranking.md` (fonte dos vendedores do Ranking e do Resumo do Dia, sem voltar à lista fixa nem mexer no model `managed=False`) e índice `MEMORY.md` atualizado. Sem alteração de código nem deploy.
- Realizado em Note_Oficial via Claude Code.

## 16/12/2026

### **09:10 - Commit — Django 5.2.20 (correção de segurança CVE-2026-132092)**
- `requirements.txt`: Django 5.2.7 → 5.2.20, mesma série; corrige a injeção de SQL em lookups `range`/`in` com `%` (CVE-2026-132092) e as demais falhas da 5.2 até esta versão. Nenhuma outra biblioteca mudou (todas já fixadas com `==`).
- Validação em ambiente temporário com as versões da imagem e banco descartável: `pip check`, `manage.py check`, `makemigrations --check` sem mudanças, 14 testes OK antes e depois, página inicial do Streamlit sem exceção, sem avisos de descontinuação.
- Realizado em Note Oficial via Claude Code.

### **12:42 - Commit — Correções de segurança das bibliotecas (auditoria de 16/12/2026)**
- Skill com-manutencao-stack, Ondas 1 e 2 autorizadas pelo usuário (inclui trocas de versão principal). `requirements.txt`: anyio==4.14.2, black==26.10.1, certifi==2026.11.20, GitPython==3.2.1, h11==0.16.0, idna==3.22, itsdangerous==2.2.0, pathspec==1.0.4, pillow==13.0.0, protobuf==6.33.5, pyarrow==23.0.1, Pygments==2.20.0, python-dotenv==1.2.2, python-multipart==0.0.34, pytokens==0.4.1, requests==2.34.2, sqlparse==0.6.0, starlette==1.10.0, streamlit==1.66.1, tornado==6.6.2, urllib3==2.8.1, uvicorn==0.58.0, websockets==17.4. `requirements.lock` alinhado quando existe.
- Validação em ambiente temporário com as versões da imagem e banco descartável (pgvector pg14): `pip check`, `manage.py check`, `makemigrations --check` sem mudanças e a suíte de testes inteira, iguais antes e depois.
- Imagem anterior guardada na VPS como `rollback-20261216s`.
- Realizado em Note Oficial via Claude Code.

### **13:36 - Commit — components.html trocado por st.iframe (aviso do Streamlit 1.66)**
- O Streamlit 1.66.1 avisa que `st.components.v1.html` será removido e indica `st.iframe`. `dashboard/panels.py` (6 painéis) e `pages/01_🎬_Slideshow.py` (2 scripts) passam a usar `st.iframe(html, height=N)`; os scripts invisíveis usam `height=1` (o `st.iframe` não aceita 0).
- Achado no teste em navegador: desde a 1.66 o iframe não traz o atributo `height`, e o ajuste de altura dos painéis nas TVs (que o lia) parou de agir. O script agora usa a altura desenhada quando o atributo não existe, devolve `scrolling="no"` aos iframes (o `st.iframe` vem com `auto`; era o `scrolling=False` do `components.html`) e é reaplicado a cada segundo, para cada painel novo da rotação.
- Validação: rotação completa no navegador (banco local, janela 1366×700): painéis ajustados à tela, sem barra de rolagem, sem aviso no registro; AppTest das 3 páginas sem exceção; 14 testes OK.
- Realizado em Note Oficial via Claude Code.

### **14:15 - Commit — Fechamento da sessão de 16/12/2026**
- Memória nova `streamlit_166_st_iframe.md` (gotchas do `st.iframe` no Streamlit 1.66: sem atributo `height`, sem `height=0`, `scrolling=auto`). Sem alteração de código nem deploy.
- Em produção na sessão: Django 5.2.20 (`2340165`), correções de segurança das bibliotecas com Streamlit 1.66.1 e Pillow 13 (`1791878`) e `st.iframe` com o ajuste de altura restaurado (`927982a`).
- Realizado em Note Oficial via Claude Code.


## 17/12/2026

### **13:21 - Commit — Banco local renomeado para `oficial_db_local`**
- Referências ao banco local do legado atualizadas: container `sga_db_local` → `oficial_db_local`, banco `sga_multiapp` → `oficial_db`, `~/.sga_credentials` → `~/.oficial_credentials` (scripts `rodar-aplicacao.sh`/`predeploy.sh`, comentários, `.env.example`, documentação de estado atual e memórias). Registros históricos mantidos como estavam.
- Arquivos alterados: .claude/memory/ambiente-local-banco.md, .claude/memory/migracao_oficial_db_dashboard.md, .claude/memory/projeto_dashboard_visao_geral.md, .env.example, scripts/rodar-aplicacao.sh, documentacao/Ajustes.md
- Realizado em Note Oficial via Claude Code.
