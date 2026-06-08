<!--
Sync Impact Report
==================
Version change: template (unversioned placeholders) → 1.0.0
Modified principles:
  - [PRINCIPLE_1_NAME] → I. Estrutura e Stack (Monorepo)
  - [PRINCIPLE_2_NAME] → II. Diretrizes de Segurança
  - [PRINCIPLE_3_NAME] → III. Regras de Negócio e Persistência
  - [PRINCIPLE_4_NAME] → IV. Padrões de UI/UX
  - [PRINCIPLE_5_NAME] → V. Padrões de Backend (.NET)
Added sections:
  - Technology Stack & Monorepo Layout
  - Development Workflow & Quality Gates
Removed sections:
  - Template placeholder comments and example principles
Templates requiring updates:
  - .specify/templates/plan-template.md — ✅ updated
  - .specify/templates/spec-template.md — ✅ updated
  - .specify/templates/tasks-template.md — ✅ updated
  - .specify/templates/checklist-template.md — ✅ no changes required
  - .cursor/rules/specify-rules.mdc — ✅ updated
Follow-up TODOs: none
-->

# Finance Tracker v2 Constitution

## Core Principles

### I. Estrutura e Stack (Monorepo)

O projeto DEVE ser organizado como monorepo com fronteiras claras entre camadas.

- **Backend**: .NET 8 ou 9 com Minimal APIs, código-fonte em `/backend`.
- **Frontend**: React com TypeScript e Vite, código-fonte em `/frontend`.
- **Banco de Dados**: PostgreSQL provisionado via Docker Compose; acesso exclusivo
  via Entity Framework Core no backend.
- **Estado e Formulários**: Zustand para estado global; React Hook Form + Zod para
  validação no frontend.

**Rationale**: Monorepo com stacks definidas evita deriva arquitetural e garante que
cada feature seja implementada nos diretórios e tecnologias corretos.

### II. Diretrizes de Segurança

Segurança é não negociável em autenticação, validação e exposição de dados.

- **Autenticação**: Customizada via JWT gerado pelo backend. Senhas DEVEM ser
  criptografadas com BCrypt ou Argon2id.
- **Claims JWT obrigatórias**: `id`, `email` e `currency` (moeda padrão do usuário).
- **Validação dupla**: Zod na UI e revalidação obrigatória no backend com
  FluentValidation antes de qualquer operação de persistência.
- **Proteção de dados**: PROIBIDO retornar entidades puras do banco nas respostas da
  API; usar sempre DTOs.

**Rationale**: JWT com claims mínimas, hash forte de senhas, validação em duas
camadas e DTOs reduzem superfície de ataque e vazamento de schema interno.

### III. Regras de Negócio e Persistência

Regras de domínio financeiro DEVEM ser implementadas de forma explícita e
consistente entre frontend e backend.

- **Internacionalização e tema**: No primeiro acesso, detectar idioma (PT/EN) e tema
  (Light/Dark) a partir das preferências do navegador.
- **Moeda (Currency)**: Moeda de exibição (BRL, USD) DEVE estar atrelada ao perfil do
  usuário no banco — NÃO ao idioma do navegador.
- **Transações parceladas (abordagem física)**: Ao criar N parcelas, o backend DEVE
  gerar N registros físicos incrementando o mês, vinculados por `ParentTransactionId`.
  A descrição DEVE incluir o sufixo `(X/N)`.
- **Transações recorrentes**: Persistir ativas e projetadas mês a mês até remoção
  explícita da flag de recorrência pelo usuário.
- **Inserção em lote (Bulk Add)**: Na tela de transações, adição múltipla ocorre
  apenas em memória no React; persistência via único POST em lote (array).

**Rationale**: Regras explícitas de parcelamento físico, recorrência e bulk evitam
inconsistências de saldo e comportamento divergente entre UI e API.

### IV. Padrões de UI/UX

A interface DEVE seguir padrões visuais e de interação uniformes.

- **Estilização**: Tailwind CSS + componentes primitivos shadcn/ui — uso obrigatório.
- **Gráficos**: Recharts obrigatório; gráficos DEVEM reagir ao seletor de período
  (1 mês, 1 ano, etc.).
- **Navegação**: Menu lateral colapsável à esquerda via botão gatilho; em mobile,
  DEVE virar Drawer/Sheet sobreposto.
- **Feedback visual**: Skeleton Screens obrigatórios para tabelas e gráficos durante
  carregamento assíncrono (loading state).

**Rationale**: Stack UI padronizada e feedback de carregamento consistente melhoram
usabilidade e reduzem código ad hoc de estilo.

### V. Padrões de Backend (.NET)

O backend DEVE priorizar performance de leitura e contratos assíncronos explícitos.

- **Performance de leitura**: Aplicar explicitamente `.AsNoTracking()` em todas as
  queries de leitura para gráficos e relatórios.
- **Assincronismo**: Todos os métodos de I/O e banco de dados DEVEM ser assíncronos
  e propagar obrigatoriamente `CancellationToken`.

**Rationale**: `AsNoTracking` em leituras e `CancellationToken` end-to-end evitam
overhead de change tracking e permitem cancelamento cooperativo sob carga.

## Technology Stack & Monorepo Layout

```text
finance_tracker_v2/
├── backend/          # .NET 8/9 Minimal APIs, EF Core, FluentValidation, JWT
├── frontend/         # React + TS + Vite, Zustand, RHF + Zod, Tailwind, shadcn/ui
├── docker-compose.yml  # PostgreSQL (+ pgAdmin para desenvolvimento)
└── specs/            # Documentação de features (Spec Kit)
```

Dependências obrigatórias por camada:

| Camada    | Tecnologias obrigatórias                                      |
|-----------|----------------------------------------------------------------|
| Backend   | .NET Minimal APIs, EF Core, FluentValidation, JWT, BCrypt/Argon2id |
| Frontend  | React, TypeScript, Vite, Zustand, React Hook Form, Zod, Tailwind, shadcn/ui, Recharts |
| Infra     | PostgreSQL 16 via Docker Compose                               |

## Development Workflow & Quality Gates

Todo trabalho de feature DEVE passar pelos gates abaixo antes de merge:

1. **Constitution Check** (em `plan.md`): Verificar aderência aos cinco princípios.
2. **Validação dupla**: Todo endpoint que recebe input DEVE ter FluentValidation;
   formulários correspondentes no frontend DEVEM ter schema Zod equivalente.
3. **DTO boundary**: Code review DEVE rejeitar retorno de entidades EF Core em
   responses.
4. **Regras de transação**: Parcelamento físico, recorrência e bulk POST DEVEM ser
   cobertos em specs de features que tocam transações.
5. **UI compliance**: Telas com tabelas ou gráficos DEVEM incluir Skeleton durante
   loading; gráficos DEVEM respeitar filtro de período.

Violações DEVEM ser documentadas na tabela "Complexity Tracking" do `plan.md` com
justificativa e alternativa rejeitada.

## Governance

Esta constituição supersede práticas ad hoc e guia todas as fases do Spec Kit
(`/speckit-specify`, `/speckit-plan`, `/speckit-tasks`, `/speckit-implement`).

**Procedimento de emenda**:

1. Propor alteração com rationale e impacto nos templates em `.specify/templates/`.
2. Atualizar `.specify/memory/constitution.md` e incrementar versão semanticamente.
3. Propagar mudanças aos templates e à seção Spec Kit em `.cursor/rules/specify-rules.mdc`.
4. Registrar Sync Impact Report como comentário HTML no topo da constituição.

**Versionamento da constituição**:

- **MAJOR**: Remoção ou redefinição incompatível de princípio.
- **MINOR**: Novo princípio ou expansão material de seção.
- **PATCH**: Clarificações, correções de redação, refinamentos não semânticos.

**Revisão de conformidade**: Cada PR e cada `plan.md` DEVEM referenciar e validar
os princípios aplicáveis. Desvios exigem entrada em Complexity Tracking.

**Version**: 1.0.0 | **Ratified**: 2026-06-07 | **Last Amended**: 2026-06-07
