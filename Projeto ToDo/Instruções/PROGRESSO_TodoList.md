# TodoList — Acompanhamento do Projeto

> Complemento do `PROJECT_TodoList.md` (documento mestre, que permanece como instruções).
> Por decisão da equipe (15/11/2026), as atualizações de progresso, decisões e histórico são registradas **neste arquivo**.

## Estado atual

- **Etapa atual:** Etapa 7 concluída (testes finais, correções, ícone, APK assinado e README). Próximo: verificar a Etapa 6 e seguir para a Etapa 8 (documentação final).
- **Status geral:** App funcional com login local, tarefas/categorias por usuário (Room), tema black, feriados (BrasilAPI + Ktor, com cache offline) e lembretes (WorkManager).
- **Progresso:** ~90% (implementação e testes concluídos; falta a documentação final).
- **Última atualização:** 16/11/2026.
- **Pendências principais:**
  - Etapa 6 (Google Agenda/ClickUp) está fora do escopo pela D4 — registrar como não implementada.
  - Etapa 8: `DOCUMENTACAO_FINAL.md` e relatório técnico (3 a 6 páginas, exigido pela proposta).
  - Diário de IA consolidado (`Diario_de_IA.md` na raiz do repositório) — responsabilidade da equipe.
  - Guardar uma cópia de segurança da chave de assinatura (`%USERPROFILE%\.todolist-keys\`).

## Decisões da equipe

| # | Data | Decisão |
|---|---|---|
| D1 | 15/11/2026 | Repositório: `github.com/BG0010/programa-o-mobile`, projeto dentro da pasta `Projeto ToDo`. Branch de trabalho: `main`. |
| D2 | 15/11/2026 | Pacote / applicationId: `com.todolist.app` (criado do zero, sem reaproveitar pacote anterior). |
| D3 | 15/11/2026 | Arquitetura aprovada: MVVM + Repository, Room, DataStore, Navigation Compose (Bottom Navigation), Coroutines/Flow, Material 3. |
| D4 | 15/11/2026 | Evitar API externa sempre que possível; **nenhuma API paga**. Integrações Google Agenda/ClickUp ficam fora até nova decisão. |
| D5 | 15/11/2026 | Atualizações de progresso registradas neste arquivo em vez do documento mestre. |
| D7 | 15/11/2026 | Nome exibido no app: **TodoList** (o protótipo usa "Prazo Certo"; apenas o visual foi seguido). |
| D8 | 15/11/2026 | Categorias: 4 padrão do protótipo (Estudos, Trabalho, Pessoal, Casa) + tela em Ajustes para criar, editar e excluir. |
| D9 | 15/11/2026 | Perfil: apenas nome local editável (DataStore), sem e-mail e sem login. |
| D10 | 15/11/2026 | minSdk elevado de 24 para **26** para usar `java.time` (datas/horários) sem desugaring. |
| D11 | 15/11/2026 | Não há tela "Dashboard" separada: como no protótipo, a tela **Tarefas** é a inicial e contém o resumo do dia e o progresso. |
| D12 | 15/11/2026 | **Login e cadastro** (pedido da equipe): contas locais no aparelho, cada tarefa/categoria pertence a um usuário. Como isso exige o banco, as Etapas 3 e 4 foram executadas juntas. Substitui a D9 (perfil agora tem nome + e-mail, nome editável). |
| D13 | 15/11/2026 | Senhas guardadas apenas como hash **PBKDF2-HMAC-SHA256** (120.000 iterações, salt aleatório de 16 bytes). Sessão = id do usuário no DataStore. Não há servidor: contas não sincronizam entre aparelhos. |
| D14 | 15/11/2026 | **Tema black** (fundo #000000) como padrão; interruptor "Tema black" em Ajustes alterna para o tema claro do protótipo. Preferência salva no DataStore. |
| D15 | 15/11/2026 | "Urgência automática" desligada → novas tarefas começam com selo manual "Tranquilo". Tarefa pendente vencida sempre aparece como Atrasada. |
| D16 | 15/11/2026 | Excluir categoria não exclui tarefas: elas ficam "Sem categoria" (FK `SET_NULL`). Nome de categoria único por usuário (sem diferenciar maiúsculas). |
| D17 | 15/11/2026 | Lembretes com **WorkManager** (horário aproximado; o Android pode atrasar alguns minutos em economia de bateria). Evitado alarme exato, que exige permissão especial. Regra: 30 min antes do horário da tarefa; sem horário, às 9h do dia. |
| D18 | 15/11/2026 | Notificações **desligadas por padrão**; ao ativar, o app pede a permissão do Android 13+. Antes de notificar, o worker confere no banco se a tarefa ainda existe, está pendente e pertence ao usuário logado. |
| D19 | 15/11/2026 | Feriados ficam em cache no Room (tabela `holidays`, banco v2 com migração automática): após o primeiro download o calendário mostra feriados sem internet. Falha de rede não bloqueia o calendário (card "Feriados indisponíveis" + "Tentar de novo"). |
| D20 | 15/11/2026 | Ktor fixado em 3.3.3 e kotlinx-serialization em 1.9.0: são as últimas versões compatíveis com o Kotlin 2.2.10 do projeto. |
| D21 | 15/11/2026 | Confirmado pela equipe: a **BrasilAPI (feriados) é a API externa da entrega final** (requisito "API externa com Ktor e corrotinas" da proposta). |
| D22 | 16/11/2026 | APK de release assinado com chave guardada **fora do repositório** (`%USERPROFILE%\.todolist-keys\todolist-release.jks` + `keystore.properties`). O Gradle lê esse arquivo se existir; sem ele, o release sai sem assinatura. `*.jks`, `*.keystore` e `keystore.properties` estão no `.gitignore`. |
| D23 | 16/11/2026 | Ícone do app = logo da tela de login (degradê azul #1F6FFF→#0B5CF5 + check branco), como ícone adaptativo vetorial (com versão monocromática). PNG 512×512 em `docs/icone/` e `entrega/`. |
| D24 | 16/11/2026 | Consulta à BrasilAPI com prazo máximo garantido de 15 s (inclui o DNS). R8/minificação continua desligado no release (APK de ~14 MB) para não arriscar quebras com Ktor/serialization/Room perto da entrega. |
| D6 | 15/11/2026 | API externa aprovada: **BrasilAPI — Feriados nacionais**, consumida com Ktor + corrotinas, exibida no calendário. Gratuita, sem chave/credencial. Implementação prevista na Etapa 5 (com tratamento de falha de rede: o app funciona normalmente sem ela). |

### Observação sobre D4 × D6

A proposta do Trabalho Final exige "Consumo de API externa com Ktor e corrotinas". A BrasilAPI (`https://brasilapi.com.br/api/feriados/v1/{ano}`) atende ao requisito sem custo e sem credenciais, respeitando a D4.

## Etapa 0 — Análise e planejamento

- [x] Analisar o documento mestre.
- [x] Analisar o protótipo do Figma Make (11 capturas em `Instruções/IMG`).
- [x] Identificar telas e fluxos: Tarefas (inicial, com resumo do dia e filtros Todas/Urgentes/Hoje/Concluídas), Nova/Editar tarefa, Detalhes, Calendário, Estatísticas, Ajustes (+ Categorias).
- [x] Definir a arquitetura inicial (D3).
- [x] Definir o escopo do MVP (seção 4.1 do documento mestre, sem integrações — D4).
- [x] Registrar dúvidas e dependências (protótipo visual e API externa).

## Etapa 1 — Configuração do projeto ✅

- [x] Criar o projeto Android (Kotlin, Jetpack Compose, Gradle Kotlin DSL, version catalog).
- [x] Configurar tema inicial Material 3 (`ui/theme`) — paleta **provisória**, será ajustada ao protótipo.
- [x] Organizar estrutura de pacotes (apenas o que existe: `MainActivity.kt` e `ui/theme`).
- [x] Confirmar que compila (`assembleDebug`), testes unitários passam (`testDebugUnitTest`) e o app abre no emulador Pixel_8.

## Etapa 2 — Estrutura visual e navegação ✅

- [x] Navegação principal: `NavHost` + Bottom Navigation (Tarefas, Calendário, Estatísticas, Ajustes) e rotas internas (nova tarefa, detalhes, edição).
- [x] Componentes reutilizáveis (`ui/components`): `AppCard`, `ScreenHeader`, `IconTile`, `InfoRow`, `EmptyState`, `UrgencyBadge`, `CategoryChip`, `Pill`, `TaskCard`.
- [x] Tela Tarefas: cabeçalho com data, saudação e progresso do dia; busca; filtros com contador de urgentes; lista ordenada por prioridade; estado vazio; botão +.
- [x] Telas Detalhes, Nova/Editar tarefa (data rápida, seletores de data/hora, selo automático/manual, categoria, subtarefas), Calendário (faixa semanal), Estatísticas (calculadas a partir dos dados) e Ajustes.
- [x] Tema ajustado às cores do protótipo (claro e escuro).
- [x] Conferência visual com a referência no emulador (Pixel_8).

**Ainda não funcionam (próximas etapas):** salvar tarefa, concluir/reabrir, excluir, marcar subtarefa, gerenciar categorias (Etapa 3); persistência, nome do usuário e preferências salvas (Etapa 4); sino de lembretes e feriados (Etapa 5).
Os dados exibidos vêm de `InMemoryTaskRepository` (**temporários**, recriados a cada abertura).

Regras de urgência automática: prazo vencido → Atrasada; hoje ou amanhã → Urgente; até 3 dias → Atenção; depois → Tranquilo. Selo manual pode ser escolhido no formulário; tarefa pendente com prazo vencido sempre aparece como Atrasada.

Diferença intencional em relação ao protótipo: o item "Cor principal" de Ajustes não foi incluído (fora do escopo do documento mestre); a área "Sobre" com os criadores foi adicionada (exigida pelo documento mestre).

## Etapas 3 e 4 — Funcionalidades de tarefas + Persistência local (Room) ✅

**Tarefas**
- [x] Criar e editar (título obrigatório, máx. 80 caracteres; descrição; data/hora; selo; categoria; subtarefas).
- [x] Excluir com confirmação (botão na tela de detalhes e gesto de arrastar o card para a esquerda; ação acessível para TalkBack).
- [x] Concluir e reabrir (checkbox no card e botão nos detalhes); marcar subtarefas.
- [x] Prioridade (selo automático/manual), categoria e prazo; pesquisa e filtros.

**Categorias:** criar, editar (nome + 8 cores), excluir com confirmação; 4 padrão criadas para cada nova conta.

**Usuários:** tela única de login/cadastro com validação (nome, e-mail, senha ≥ 6, confirmação), mostrar/ocultar senha, mensagem genérica "E-mail ou senha incorretos", e-mail duplicado recusado; editar nome e sair da conta (com confirmação) em Ajustes.

**Persistência**
- [x] Room: `users`, `categories`, `tasks`, `subtasks` com chaves estrangeiras (CASCADE/SET_NULL) e índice único de e-mail. Esquema exportado em `app/schemas/`.
- [x] Todas as consultas filtram por `userId` — um usuário nunca acessa dados de outro.
- [x] DataStore: sessão, tema, urgência automática.
- [x] Erros de leitura/gravação tratados: operações em `launchSafely` com mensagem no Snackbar; DataStore corrompido volta aos padrões.
- [x] Os dados temporários da Etapa 2 (`InMemoryTaskRepository`) foram removidos.

**Arquitetura adicionada:** `data/local` (entidades, DAOs, banco, conversores), `data/preferences`, `data/security`, `data/repository` (`AuthRepository`, `RoomTaskRepository`), `domain/AuthValidator`, `ui/BaseViewModel` + Snackbar global, `ui/screens/auth`, `ui/screens/categories`.

### Testes realizados (15/11/2026)

Unitários (`testDebugUnitTest`): **9 de 9 passando** — regras de urgência (4) e autenticação/validação/hash (5).

Manuais no emulador Pixel_8 (instalação limpa):
| Cenário | Resultado |
|---|---|
| Entrar com campos vazios / senha curta / senhas diferentes | Mensagens de validação exibidas ✅ |
| Cadastro → entra direto, lista vazia com instrução | ✅ |
| Criar tarefa, editar título/categoria/subtarefas | ✅ |
| Marcar subtarefa, concluir e reabrir tarefa | ✅ |
| Fechar o app (force-stop) e abrir: sessão e tarefas mantidas | ✅ |
| Atualizar o APK mantendo dados | ✅ |
| Arrastar para excluir: Cancelar mantém, Excluir remove + aviso | ✅ |
| Categoria com nome duplicado ("estudos" × "Estudos") recusada | ✅ |
| Excluir categoria com tarefa: tarefa fica sem categoria | ✅ |
| Sair da conta (confirmação) → tela de login | ✅ |
| Login com senha errada → "E-mail ou senha incorretos" | ✅ |
| Segundo usuário: não vê tarefas nem categorias do primeiro | ✅ |
| Cadastro com e-mail já usado (maiúsculas) recusado | ✅ |
| Voltar ao primeiro usuário: vê apenas as próprias tarefas | ✅ |
| Alternar tema black/claro e reiniciar: preferência mantida | ✅ |
| Crashes no logcat durante os testes | 0 ✅ |

Problemas encontrados e corrigidos na revisão: subtarefa e interruptores só respondiam ao toque na caixinha (linha inteira agora é tocável); saudação usava nome completo (agora primeiro nome); ícones da barra de status escuros no tema black.

## Etapa 5 — Calendário, lembretes e estatísticas ✅

- [x] Tarefas no calendário e consulta por data (desde a Etapa 2, agora com dados reais).
- [x] **Feriados nacionais (BrasilAPI + Ktor)**: `data/remote/BrasilApiService` (timeout 10 s, `expectSuccess`, JSON tolerante a campos novos), `HolidayRepository` com cache no Room e mensagens de erro por tipo (sem internet, timeout, ano inexistente, servidor fora, resposta inválida). Ponto laranja na faixa semanal e card "Feriado nacional" no dia.
- [x] **Lembretes**: `notifications/ReminderScheduler` (sincroniza agendamentos com tarefas, sessão e preferência), `ReminderWorker` (confere tarefa/usuário antes de notificar), canal de notificação, ícone próprio.
- [x] Permissão `POST_NOTIFICATIONS` pedida ao ativar; negação explicada; interruptor aparece desligado se a permissão for revogada.
- [x] Sino do cabeçalho mostra os próximos 5 lembretes e o estado das notificações (ícone diferente quando desativadas).
- [x] Estatísticas com dados reais (desde a Etapa 4).
- [x] **Teste manual no emulador (15 e 16/11/2026)**:
  1. ✅ Migração v1→v2: banco montado no formato v1 (a partir de `schemas/1.json`) com conta, categorias, tarefa e subtarefa → após abrir a versão nova, login funciona e todos os dados estão presentes. (Os dados antigos do emulador tinham sido perdidos quando o sistema fechou o emulador por falta de memória.)
  2. ✅ Feriados reais da BrasilAPI: "Proclamação da República" em 15/11 e "Dia da consciência negra" em 20/11, com ponto laranja na faixa semanal.
  3. ✅ Modo avião: jan/2027 (não baixado) → "Sem conexão com a internet" + "Tentar de novo"; nov/2026 continua mostrando feriados (cache); internet de volta + "Tentar de novo" → "Confraternização mundial" em 01/01/2027.
  4. ✅ (16/11, refeito em conta nova — o emulador perdeu os dados de novo) Permissão concedida, tarefa "Lembrete A" às 23:40 → sino mostra "Aviso às 23:10"; às 23:10:01 chegou a notificação "Lembrete A — Vence hoje às 23:40".
  5. ✅ Permissão negada → "Permissão negada. Ative as notificações do TodoList nas configurações do Android."; segunda tentativa, permitindo → interruptor ligado.
  6. ✅ "Lembrete B" (mesmo horário) concluída antes do aviso → some do sino, só 1 agendamento no WorkManager e nenhuma notificação às 23:10.
  7. ✅ "Lembrete C" com aviso às 23:15 → sair da conta cancela o agendamento (0 jobs no JobScheduler); às 23:16 nenhuma notificação nova. Nenhum crash no logcat.

Testes unitários: **15 de 15 passando** (novos: `RemindersTest` 3, `HolidayRepositoryTest` 3 com MockEngine — sucesso + cache, erro 500 sem apagar cache, 404 e sem internet).

## Etapa 7 — Testes e correções ✅

- [x] Fluxos principais no **APK de release assinado** (Pixel_8, Android 14), conta nova: cadastro, criar 4 tarefas (com horário, categorias e subtarefas), editar, marcar subtarefa, concluir, calendário, estatísticas, ajustes.
- [x] Persistência: force-stop e reabrir → sessão, tarefas, subtarefas e conclusão mantidas. Atualização do APK (`install -r`) manteve os dados.
- [x] Campos vazios e inválidos: login vazio ("Informe seu e-mail/senha"), cadastro vazio, e-mail inválido, senha com menos de 6 caracteres, senhas diferentes; "Salvar tarefa" desativado sem título.
- [x] Permissões concedidas e negadas (Etapa 5, passos 4–7).
- [x] Sem internet: modo avião → "Sem conexão com a internet." + "Tentar de novo"; ao reconectar, feriados de 2027 carregados ("Confraternização mundial").
- [x] Falhas na integração: DNS travado no emulador → depois de 15 s, "A BrasilAPI demorou para responder." (ver problema abaixo).
- [x] Acessibilidade: descrições de ícones e dias do calendário conferidas pela árvore de acessibilidade ("Domingo, 15 de novembro, feriado"; "Remover subtarefa …"). Corrigido o plural "1 concluídas" → "1 concluída" no gráfico de estatísticas.
- [x] Ícone novo conferido na tela inicial do emulador.
- [x] Build final: `assembleRelease` assinado (v2, verificado com `apksigner`), **16 de 16** testes unitários passando (novo: chamada travada desiste no prazo). 0 crashes e 0 ANR no logcat durante os testes.

**Entregáveis gerados:** `README.md` (instalação, requisitos, capturas, execução), `docs/screenshots/` (7 telas), `docs/icone/ic_launcher_512.png`, `entrega/TodoList-v1.0.apk` (assinado; não versionado no git) e `entrega/ic_launcher_512.png`.

**Observações (comportamento atual, não são erros):**
- A urgência compara só a **data**: tarefa de hoje com horário já passado continua "Vence hoje"/Urgente até o fim do dia (regra da Etapa 2).
- Sair do formulário de tarefa pelo botão Voltar descarta o que foi digitado sem pedir confirmação.

### Ambiente e versões utilizadas

| Item | Versão |
|---|---|
| Android Gradle Plugin | 9.3.3 (Kotlin embutido) |
| Kotlin / plugin Compose | 2.2.10 |
| Gradle | 9.5.0 |
| Compose BOM | 2026.02.01 |
| compileSdk / targetSdk / minSdk | 37 / 37 / 26 |
| Navigation Compose | 2.10.2 |
| Lifecycle (ViewModel/Compose) | 2.11.0 |
| Material Icons Extended | 1.7.8 |
| Room | 2.8.5 (KSP 2.3.14) |
| DataStore Preferences | 1.2.1 |
| Ktor client (android, content-negotiation) | 3.3.3 |
| kotlinx-serialization-json | 1.9.0 |
| WorkManager | 2.11.2 |
| JDK do build | JBR 25 do Android Studio |

Se o build falhar em outra máquina por versão, usar como alternativa as versões do arquivo `versios_libs_fails.txt` (AGP 8.13.2, Kotlin 2.0.21, Compose BOM 2024.09.00 etc.).

## Problemas encontrados

| Data | Problema | Causa | Solução |
|---|---|---|---|
| 15/11/2026 | Build recusado pelo AGP: "project path contains non-ASCII characters". | Pasta do OneDrive contém acentos (`Instituição`, `Programação`). | `android.overridePathCheck=true` em `gradle.properties`. |
| 15/11/2026 | Telas internas sobrepostas à barra de status; botões e interruptores com lilás padrão do M3; vão nas barras de progresso. | Insets não aplicados no cabeçalho; cores `secondaryContainer`/`surfaceContainerHighest` não definidas no tema; `gapSize` padrão. | Corrigidos na revisão da Etapa 2 (insets no `ScreenHeader`, cores no tema, `gapSize = 0.dp`). |
| 15/11/2026 | Testes unitários falhavam com `ClassNotFoundException`. | Caminho não-ASCII no classpath do processo de testes no Windows (confirmado: em caminho sem acentos os testes passam). | `build.gradle.kts` (raiz) redireciona a pasta `build` para `%USERPROFILE%\.todolist-build` quando o caminho tem acentos. O APK de debug fica em `%USERPROFILE%\.todolist-build\_app\outputs\apk\debug\`. |

| 16/11/2026 | Calendário sem feriados e sem mensagem de erro (release no emulador). | O DNS do emulador parou de responder (DNS privado); o timeout do Ktor não interrompe a consulta de DNS, que é bloqueante, então a requisição ficava parada indefinidamente. | `HolidayRepository` passou a esperar a chamada com prazo próprio de 15 s (`withTimeout` sobre uma chamada em escopo separado) → mensagem "A BrasilAPI demorou para responder." Teste unitário simula a chamada travada. No emulador, `private_dns_mode off` restaurou a internet. |

## Como validar

1. Abrir a pasta `Projeto ToDo` no Android Studio (File › Open).
2. Aguardar o Gradle Sync e executar o app no emulador.
3. Pelo terminal: `gradlew assembleDebug testDebugUnitTest` (com `JAVA_HOME` apontando para o JBR do Android Studio).

## Histórico de alterações

| Data | Alteração |
|---|---|
| 15/11/2026 | Etapa 0: respostas da equipe registradas (D1–D5). |
| 15/11/2026 | D6: BrasilAPI (feriados) aprovada como API externa. Tentativa de acesso ao protótipo no Figma Make sem sucesso (requer login). |
| 15/11/2026 | Etapa 1: projeto Android criado (`com.todolist.app`), tema provisório, correções de caminho com acentos, build e testes OK, app aberto no emulador. |
| 15/11/2026 | Decisões D7–D11. Etapa 2: navegação, componentes e todas as telas principais com dados temporários; revisão visual no emulador e correções. Arquivos de instrução movidos para `Instruções/`. |
| 15/11/2026 | D12–D16. Etapas 3 e 4: login/cadastro local, Room (usuários, categorias, tarefas, subtarefas), DataStore, CRUD de tarefas e categorias, tema black, testes unitários e manuais. |
| 15/11/2026 | Commits das Etapas 0–4 na `main` (sem push). D17–D20. Etapa 5: feriados BrasilAPI/Ktor com cache, lembretes WorkManager, permissão de notificação, sino com próximos lembretes, banco v2, 6 testes novos. |
| 15/11/2026 | Push das Etapas 0–5 para o GitHub. D21. Testes da Etapa 5 no emulador (passos 1, 2, 3 e 5 aprovados; 4, 6 e 7 pendentes). |
| 16/11/2026 | Testes 4, 6 e 7 da Etapa 5 aprovados no emulador (notificação, tarefa concluída, sair da conta). Etapa 5 encerrada. |
| 16/11/2026 | Etapa 7: D22–D24, ícone, assinatura do release, correção do DNS travado, plural na acessibilidade, testes finais no APK assinado, README e capturas. |
| 30/11/2026 | Preparação para o Google Play: applicationId `br.com.todolist.app`, opção "Excluir conta" em Ajustes, AAB assinado, política de privacidade e página de exclusão (GitHub Pages), gráfico de destaque e capturas 1080×1920, guia `docs/play/GOOGLE_PLAY.md`. |
