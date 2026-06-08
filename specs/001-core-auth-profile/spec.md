# Feature Specification: Spec 1 — Core, Authentication & User Profile

**Feature Branch**: `001-core-auth-profile`

**Created**: 2026-06-07

**Status**: Draft

**Input**: User description: "Crie a especificação técnica para o módulo 'Spec 1: Core, Authentication & User Profile'. Esta especificação deve ditar como o backend e o frontend vão cooperar para a fundação do sistema, respeitando estritamente a constitution.md."

**Constitution**: `.specify/memory/constitution.md` v1.0.0 — todos os requisitos abaixo DEVEM
aderir aos Princípios I (Monorepo), II (Segurança), III (Moeda no perfil + i18n/tema),
IV (UI/UX) e V (Backend assíncrono).

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Cadastro de Conta (Priority: P1)

Um novo usuário acessa a tela de cadastro, preenche nome, e-mail, senha e moeda padrão,
e cria sua conta para começar a usar o sistema financeiro.

**Why this priority**: Sem cadastro não há identidade nem perfil; é o ponto de entrada
obrigatório para qualquer funcionalidade posterior.

**Independent Test**: Pode ser testado isoladamente submetendo o formulário de cadastro
com dados válidos e verificando que o usuário consegue prosseguir para login com a
conta criada.

**Acceptance Scenarios**:

1. **Given** um visitante na tela de cadastro, **When** preenche todos os campos obrigatórios
   com dados válidos e submete, **Then** a conta é criada e o usuário recebe confirmação
   visual de sucesso (redirecionamento para login ou login automático conforme fluxo).
2. **Given** um visitante na tela de cadastro, **When** informa um e-mail já cadastrado,
   **Then** o sistema exibe mensagem de erro clara sem revelar detalhes sensíveis do banco.
3. **Given** um visitante na tela de cadastro, **When** deixa campos obrigatórios vazios
   ou inválidos, **Then** mensagens de erro aparecem abaixo dos respectivos campos antes
   do envio ou após tentativa de envio.

---

### User Story 2 - Login e Sessão (Priority: P1)

Um usuário registrado informa e-mail e senha na tela de login e obtém acesso às áreas
protegidas do aplicativo com sessão ativa.

**Why this priority**: Autenticação é pré-requisito para perfil e demais módulos
financeiros; paridade de prioridade com cadastro pois ambos compõem o MVP de acesso.

**Independent Test**: Pode ser testado com credenciais de conta existente; sucesso
redireciona para área protegida e falha mantém usuário na tela de login com feedback.

**Acceptance Scenarios**:

1. **Given** um usuário com conta válida, **When** informa e-mail e senha corretos,
   **Then** recebe token de autenticação, o estado global reflete usuário logado e moeda
   padrão ativa, e é redirecionado para rota protegida.
2. **Given** um usuário na tela de login, **When** informa credenciais inválidas,
   **Then** recebe mensagem de erro genérica (ex.: "E-mail ou senha inválidos") sem
   indicar qual campo falhou.
3. **Given** um usuário autenticado, **When** executa logout, **Then** token e estado
   de sessão são removidos e o usuário é redirecionado para rota pública (login).

---

### User Story 3 - Visualização e Edição de Perfil (Priority: P2)

Um usuário autenticado consulta e atualiza seu nome e moeda padrão de exibição no perfil.

**Why this priority**: A moeda padrão impacta toda exibição financeira futura; nome
personaliza a experiência. Depende de autenticação (P1) mas é independentemente
demonstrável após login.

**Independent Test**: Após login, acessar tela de perfil, alterar nome e moeda, salvar,
e verificar que dados persistem após recarregar a página.

**Acceptance Scenarios**:

1. **Given** um usuário autenticado, **When** acessa a área de perfil, **Then** vê nome,
   e-mail (somente leitura) e moeda padrão atual retornados pelo serviço de perfil.
2. **Given** um usuário autenticado na edição de perfil, **When** altera nome e/ou
   moeda padrão com valores válidos e salva, **Then** alterações persistem e o estado
   global de moeda ativa é atualizado imediatamente.
3. **Given** um visitante sem token válido, **When** tenta acessar rota de perfil,
   **Then** é redirecionado para login.

---

### User Story 4 - Inicialização da Aplicação (Priority: P2)

No primeiro carregamento da aplicação, o sistema detecta preferências do navegador para
idioma e tema, aplicando-as globalmente, sem confundir idioma com moeda de exibição.

**Why this priority**: Cumpre Princípio III da constituição (i18n/tema vs moeda no perfil)
e define a experiência base antes de qualquer interação autenticada.

**Independent Test**: Abrir aplicação em navegador com `Accept-Language` e
`prefers-color-scheme` configurados; verificar idioma e tema aplicados sem login.

**Acceptance Scenarios**:

1. **Given** primeiro acesso com navegador em português, **When** a aplicação carrega,
   **Then** interface exibe textos em PT (ou EN se preferência for inglês).
2. **Given** primeiro acesso com `prefers-color-scheme: dark`, **When** a aplicação
   carrega, **Then** tema escuro é aplicado globalmente.
3. **Given** usuário autenticado com moeda USD no perfil e navegador em português,
   **When** a aplicação exibe valores monetários, **Then** usa USD (perfil) e não BRL
   (idioma).

---

### Edge Cases

- Tentativa de cadastro com e-mail em formato inválido ou senha com menos de 6 caracteres.
- Tentativa de login com conta inexistente vs senha incorreta (mesma mensagem genérica).
- Token JWT expirado ou ausente ao acessar rota protegida ou `GET /api/profile`.
- Atualização de perfil com nome vazio ou moeda fora do enum permitido.
- Concorrência: duas abas abertas — logout em uma aba invalida sessão na outra ao
  próximo request protegido.
- Primeiro acesso sem preferência de tema explícita no navegador (fallback para Light).
- Idioma do navegador não suportado (PT/EN) — fallback para EN.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: O sistema DEVE permitir cadastro com Name, Email, Password e DefaultCurrency.
- **FR-002**: O sistema DEVE validar entrada de cadastro e login no frontend (Zod) e
  revalidar no backend (FluentValidation) antes de persistir ou autenticar.
- **FR-003**: Senhas DEVEM ser armazenadas apenas como hash (BCrypt ou Argon2id); nunca
  em texto plano.
- **FR-004**: O sistema DEVE autenticar via e-mail/senha e emitir JWT contendo claims
  obrigatórias: `id`, `email` e `currency` (valor de DefaultCurrency do usuário).
- **FR-005**: Endpoints protegidos DEVEM exigir JWT válido no header `Authorization: Bearer`.
- **FR-006**: Respostas da API DEVEM usar DTOs — PROIBIDO retornar entidade `User` do EF Core.
- **FR-007**: Usuário autenticado DEVE consultar perfil via endpoint dedicado e receber
  `UserProfileDTO` (sem PasswordHash).
- **FR-008**: Usuário autenticado DEVE poder atualizar Name e DefaultCurrency; Email
  permanece imutável neste módulo.
- **FR-009**: E-mail DEVE ser único no cadastro; duplicata retorna erro 409 Conflict.
- **FR-010**: Frontend DEVE separar rotas públicas (Login, Cadastro) e protegidas
  (exigem token válido).
- **FR-011**: Frontend DEVE manter estado de autenticação em `useAuthStore` (Zustand):
  usuário logado, token JWT, moeda padrão ativa e ação de logout.
- **FR-012**: Token JWT DEVE ser persistido de forma segura (sessionStorage via persist
  do Zustand); limpo integralmente no logout.
- **FR-013**: Formulários de Login e Cadastro DEVEM usar React Hook Form + Zod com
  feedback de erro abaixo de cada campo.
- **FR-014**: Validação de formulário: campos obrigatórios, e-mail válido, senha mínimo
  6 caracteres, DefaultCurrency obrigatório no cadastro (enum: BRL, USD, CAD, EUR).
- **FR-015**: No primeiro carregamento, DEVE detectar idioma (PT/EN) e tema (Light/Dark)
  das preferências do navegador e aplicar na UI global.
- **FR-016**: Moeda de exibição DEVE vir exclusivamente do perfil do usuário autenticado
  (ou seleção no cadastro), NUNCA do idioma do navegador.
- **FR-017**: Operações de I/O e banco no backend DEVEM ser assíncronas com propagação
  de `CancellationToken`.
- **FR-018**: Queries de leitura de perfil DEVEM usar `.AsNoTracking()`.

### Key Entities

- **User**: Identidade do usuário no sistema. Atributos: Id (UUID), Name, Email (único),
  PasswordHash, DefaultCurrency (BRL | USD | CAD | EUR), CreatedAt.
- **UserProfileDTO**: Projeção segura do usuário para API/UI — Id, Name, Email,
  DefaultCurrency, CreatedAt (sem credenciais).
- **AuthSession** (conceitual, frontend): Token JWT + claims derivadas + flag
  `isAuthenticated` gerenciados pelo `useAuthStore`.

## Technical Architecture & Contracts

Esta seção define contratos de cooperação backend ↔ frontend exigidos para implementação
do módulo fundacional, conforme solicitação explícita e constituição v1.0.0.

### Database Schema (PostgreSQL via EF Core)

**Tabela `Users`**

| Coluna           | Tipo              | Restrições                          |
|------------------|-------------------|-------------------------------------|
| Id               | UUID              | PK, gerado no servidor              |
| Name             | varchar           | NOT NULL, max 200                   |
| Email            | varchar           | NOT NULL, UNIQUE, max 320           |
| PasswordHash     | varchar           | NOT NULL                            |
| DefaultCurrency  | varchar / enum    | NOT NULL; valores: BRL, USD, CAD, EUR |
| CreatedAt        | timestamptz       | NOT NULL, default UTC now           |

Índice único em `Email`. Migration inicial em `backend/` via EF Core.

### Backend Endpoints (.NET Minimal APIs)

Base path: `/api`. Todos os handlers assíncronos com `CancellationToken`.

#### `POST /api/auth/register`

**Request body** (`RegisterRequest`):

```json
{
  "name": "string",
  "email": "string",
  "password": "string",
  "defaultCurrency": "BRL"
}
```

**FluentValidation**: name not empty; email válido e único; password min 6 chars;
defaultCurrency ∈ {BRL, USD, CAD, EUR}.

**Comportamento**: hash da senha (BCrypt/Argon2id) → insert User → retorna DTO.

**Response**: `201 Created` + `UserProfileDTO` (sem PasswordHash).

**Erros**: `400` validação; `409` e-mail duplicado.

#### `POST /api/auth/login`

**Request body** (`LoginRequest`):

```json
{
  "email": "string",
  "password": "string"
}
```

**FluentValidation**: email e password obrigatórios.

**Comportamento**: busca por email → verifica hash → emite JWT.

**Response**: `200 OK`

```json
{
  "token": "string",
  "expiresAt": "ISO-8601",
  "user": { /* UserProfileDTO */ }
}
```

**JWT claims obrigatórias**:

| Claim    | Valor                          |
|----------|--------------------------------|
| id       | User.Id (UUID string)          |
| email    | User.Email                     |
| currency | User.DefaultCurrency           |

**Erros**: `401` credenciais inválidas (mensagem genérica).

#### `GET /api/profile`

**Auth**: JWT obrigatório.

**Comportamento**: resolve usuário pelo claim `id`; query com `.AsNoTracking()`.

**Response**: `200 OK` + `UserProfileDTO`.

**Erros**: `401` token inválido/ausente; `404` usuário não encontrado.

#### `PUT /api/profile`

**Auth**: JWT obrigatório.

**Request body** (`UpdateProfileRequest`):

```json
{
  "name": "string",
  "defaultCurrency": "USD"
}
```

**FluentValidation**: name not empty; defaultCurrency ∈ enum permitido.

**Comportamento**: atualiza apenas Name e DefaultCurrency do usuário autenticado.

**Response**: `200 OK` + `UserProfileDTO` atualizado.

**Erros**: `400` validação; `401` não autenticado.

#### DTO: `UserProfileDTO`

```json
{
  "id": "uuid",
  "name": "string",
  "email": "string",
  "defaultCurrency": "BRL",
  "createdAt": "ISO-8601"
}
```

### Frontend Architecture (React + TypeScript)

**Localização**: `frontend/src/`.

#### Roteamento

| Tipo       | Rotas              | Comportamento                                      |
|------------|--------------------|----------------------------------------------------|
| Pública    | `/login`, `/register` | Acessível sem token; redireciona para home se já autenticado |
| Protegida  | `/`, `/profile`, demais módulos futuros | `ProtectedRoute` verifica token em `useAuthStore`; senão redirect `/login` |

#### Telas Login e Cadastro

- **Stack**: React Hook Form + Zod + shadcn/ui (Input, Button, Label, Select) + Tailwind.
- **Login schema (Zod)**: email (email válido), password (min 6).
- **Register schema (Zod)**: name (min 1), email, password (min 6), defaultCurrency (enum).
- **UX**: mensagem de erro abaixo de cada campo (`FormMessage`); desabilitar submit
  durante request; toast ou inline para erros de API.

#### `useAuthStore` (Zustand)

Estado mínimo:

```typescript
{
  user: UserProfileDTO | null;
  token: string | null;
  activeCurrency: Currency; // espelha user.defaultCurrency
  isAuthenticated: boolean;
  login(token, user): void;
  logout(): void;
  setUser(user): void;
  setActiveCurrency(currency): void;
}
```

- **Persist**: `sessionStorage` (middleware `persist`) — chave ex.: `auth-storage`.
- **Logout**: limpa store + sessionStorage + redirect `/login`.
- **Interceptor HTTP**: injeta `Authorization: Bearer {token}` em requests protegidos.

#### Inicialização da Aplicação (bootstrap)

No mount raiz (`App` ou provider dedicado), antes de rotas:

1. **Tema**: ler `window.matchMedia('(prefers-color-scheme: dark)')` → aplicar classe
   `dark` no `<html>` ou theme provider (Light fallback).
2. **Idioma**: ler `navigator.language` → PT se prefixo `pt`, senão EN (fallback).
3. **Moeda**: NÃO inferir do idioma; usar `useAuthStore.activeCurrency` somente após
   login/cadastro bem-sucedido.

Stores complementares (fora escopo de implementação detalhada, mas referenciados):
`useThemeStore`, `useLocaleStore` — ou slice único de preferências UI.

### Backend ↔ Frontend Cooperation Flow

```text
[Cadastro]
  Form (Zod) → POST /api/auth/register (FluentValidation) → 201 UserProfileDTO
  → opcional: auto-login via POST /api/auth/login

[Login]
  Form (Zod) → POST /api/auth/login → JWT + UserProfileDTO
  → useAuthStore.login(token, user) → redirect rota protegida

[Perfil]
  GET /api/profile (Bearer) → preenche store
  PUT /api/profile (Bearer) → atualiza store + activeCurrency

[Logout]
  useAuthStore.logout() → limpa token → redirect /login
```

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: Novo usuário completa cadastro e primeiro login em menos de 2 minutos
  sem assistência.
- **SC-002**: 100% das tentativas de acesso a rotas protegidas sem token válido resultam
  em redirecionamento para login (zero exposição de conteúdo protegido).
- **SC-003**: Após atualizar moeda no perfil, 100% das telas autenticadas refletem a
  nova moeda na mesma sessão sem recarregar manualmente.
- **SC-004**: 95% dos usuários com dados válidos concluem cadastro ou login na primeira
  tentativa (erros de validação exibidos abaixo dos campos correspondentes).
- **SC-005**: No primeiro acesso, idioma e tema do navegador são aplicados em menos de
  1 segundo após carregamento inicial da página.

## Assumptions

- Escopo limitado a e-mail/senha; OAuth, recuperação de senha e verificação de e-mail
  ficam fora deste módulo (features futuras).
- Email é imutável após cadastro neste Spec 1.
- JWT expiration e refresh token não são especificados aqui; assume-se expiração fixa
  configurável no backend (ex.: 24h) com re-login necessário ao expirar.
- Rotas protegidas pós-login redirecionam para `/` (dashboard placeholder) até módulos
  financeiros existirem.
- `sessionStorage` é o mecanismo aceito de persistência segura do token neste MVP;
  httpOnly cookies podem ser avaliados em feature de hardening futura.
- Idiomas suportados na UI: PT e EN apenas.
- CAD e EUR incluídos no enum de moeda conforme solicitação; formatação locale-specific
  de cada moeda será refinada em módulos de exibição financeira.
