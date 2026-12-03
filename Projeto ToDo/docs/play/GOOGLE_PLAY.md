# Publicação no Google Play

## Arquivos

| Item | Arquivo |
|---|---|
| App Bundle assinado (upload key) | `entrega/TodoList-v1.0.aab` (não versionado; gerar com `gradlew bundleRelease`) |
| Ícone 512×512 | `docs/icone/ic_launcher_512.png` |
| Gráfico de destaque 1024×500 | `docs/play/feature_graphic_1024x500.png` |
| Capturas de tela (celular) 1080×1920 | `docs/play/01_login.png` … `07_ajustes.png` |
| Política de privacidade | https://bg0010.github.io/programa-o-mobile/todolist/privacidade.html |
| Exclusão de conta | https://bg0010.github.io/programa-o-mobile/todolist/excluir-conta.html |

- **ID do pacote:** `br.com.todolist.app` (permanente depois do primeiro envio).
- **Versão:** `versionCode 2` / `versionName 1.0` (o 1 foi usado no primeiro upload). Cada novo envio precisa de `versionCode` maior.
- **Assinatura:** a chave em `%USERPROFILE%\.todolist-keys\` é a **chave de upload**. O Google gera e guarda a chave de assinatura do app (Play App Signing). Não perca a chave de upload nem a senha.

## Ficha da loja

**Nome do app** (até 30): `TodoList - Tarefas e Lembretes`

**Descrição curta** (até 80):
`Organize tarefas com prazos, subtarefas, categorias, calendário e lembretes.`

**Descrição completa:**

```
O TodoList ajuda você a organizar o dia a dia sem complicação.

• Tarefas com data, horário, descrição e subtarefas
• Selos de urgência automáticos pela data de entrega
• Categorias com cores (Estudos, Trabalho, Pessoal, Casa e as suas)
• Calendário mensal com os feriados nacionais
• Lembretes 30 minutos antes do prazo
• Estatísticas do seu progresso
• Tema black para usar à noite
• Busca e filtros: todas, urgentes, hoje e concluídas

Privacidade em primeiro lugar: sua conta e suas tarefas ficam somente no seu aparelho. Sem anúncios, sem rastreamento e sem servidor.

Projeto acadêmico da disciplina de Programação Mobile do UNASP-SP (2026/2).
```

- **Categoria:** Produtividade
- **Tags:** Lista de tarefas, Lembretes, Produtividade

## Conteúdo do app (Política do app)

| Formulário | Resposta |
|---|---|
| Política de privacidade | URL acima. As páginas são servidas pelo GitHub Pages (Settings › Pages › branch `main`, pasta `/docs`); com o Pages desligado o Console acusa "Página não encontrada". |
| Acesso ao app | "Funcionalidades restritas" → detalhes de login: nome `Demo account`, usuário `demo@todolist.app`, senha `Demo1234`. A conta é criada automaticamente pelo app em todo aparelho (`AuthRepository.ensureDemoAccount`), porque os revisores não podem criar contas. |
| Anúncios | Não contém anúncios |
| ID de publicidade | **Não** usa (o manifesto final não tem `com.google.android.gms.permission.AD_ID`). Obrigatório responder para apps que segmentam o Android 13+. |
| Classificação de conteúdo | Questionário IARC, categoria "Utilitário, produtividade, comunicação…"; responder **Não** para violência, sexo, drogas, apostas, interação entre usuários e compartilhamento de localização → classificação Livre |
| Público-alvo | 13 anos ou mais (13–15, 16–17, 18+). Não marcar menores de 13 para evitar as regras de Famílias. |
| Apps de notícias | Não |
| Apps de saúde | Não |
| Serviços financeiros | Não |
| Governo | Não |
| ID de publicidade | Não usa |

### Segurança dos dados (Data safety)

- **O app coleta ou compartilha algum dos tipos de dados obrigatórios?** → **Não**.
  - Justificativa: os dados da conta e das tarefas são processados apenas no aparelho e nunca saem dele (a definição de "coleta" do Google é transmitir dados para fora do dispositivo). A chamada à BrasilAPI não envia dados do usuário.
- **Exclusão de dados:** informar o link `excluir-conta.html` acima (o app permite criar conta, então o campo é obrigatório).

## Passo a passo no Console

1. Criar a conta de desenvolvedor em https://play.google.com/console (taxa única de US$ 25 e verificação de identidade).
2. **Criar app** → nome, idioma padrão Português (Brasil), App, Gratuito, aceitar declarações.
3. Preencher **Configurar seu app** (todos os itens de "Conteúdo do app" acima) e a **Ficha principal da loja**.
4. **Teste › Teste fechado** → criar faixa, enviar o `TodoList-v1.0.aab`, adicionar testadores (lista de e-mails) e enviar para revisão.
5. **Conta pessoal criada depois de nov/2023:** o Google exige **pelo menos 12 testadores inscritos por 14 dias seguidos** no teste fechado antes de liberar a produção. Depois disso: **Painel › Solicitar acesso à produção**.
6. **Produção** → criar versão com o mesmo AAB (ou um novo `versionCode`), países (Brasil), enviar para revisão. A primeira revisão costuma levar de alguns dias a uma semana.
