---
title: "API Endpoints - Núcleo Financeiro"
version: "0.1.0"
status: "draft"
last_updated: "2025-11-26"
document_type: "backend_api_endpoints"
domain: "personal_finance"
tags:
  - "api"
  - "rest"
  - "backend"
---

# API Endpoints - Núcleo Financeiro

---

## 🔄 Estrutura CQRS

A API segue o padrão **CQRS** (Command Query Responsibility Segregation), separando operações de escrita (mutations) e leitura (queries):

- **Mutations (Commands)**: Endpoints POST para criar, atualizar e deletar
- **Queries**: Endpoints GET otimizados para leitura

---

## 📝 Orçamentos (Budget)

### Queries (Leitura)

- `GET /budgets`
  - Lista orçamentos do usuário autenticado
  - Retorna: Array de orçamentos com informações básicas

- `GET /budget/:budgetId/overview`
  - Visão geral de um orçamento específico
  - Inclui: resumo de envelopes, transações, saldos
  - Requer autorização (usuário deve ser owner ou participante)

### Mutations (Escrita)

- `POST /budget/create-budget`
  - Cria um novo orçamento
  - Body: `{ name, ownerId, participantIds?, type? }`
  - Tipos: PERSONAL, SHARED

- `POST /budget/update-budget`
  - Atualiza atributos básicos (nome)
  - Body: `{ budgetId, name }`
  - Requer autorização

- `POST /budget/delete-budget`
  - Soft delete de um orçamento
  - Body: `{ budgetId }`
  - Requer autorização

- `POST /budget/add-participant`
  - Adiciona participante a orçamento SHARED
  - Body: `{ budgetId, participantId }`
  - Requer autorização

- `POST /budget/remove-participant`
  - Remove participante de orçamento SHARED
  - Body: `{ budgetId, participantId }`
  - Requer autorização (não pode remover owner)

---

## 🗂️ Categorias (Category)

### Queries (Leitura)

- `GET /categories`
  - Lista categorias disponíveis (globais)
  - Retorna: Array de categorias com tipo (ESSENTIAL, LIFESTYLE, PRIORITY_FINANCIAL)

### Mutations (Escrita)

- `POST /category/create-category`
  - Cria nova categoria
  - Body: `{ name, type }`

- `POST /category/update-category`
  - Atualiza nome/tipo da categoria
  - Body: `{ categoryId, name?, type? }`

- `POST /category/delete-category`
  - Soft delete de categoria
  - Body: `{ categoryId }`
  - Valida se categoria está em uso (transações ou envelopes)

---

## 💰 Envelopes (Envelope)

### Queries (Leitura)

- `GET /envelopes?budgetId={budgetId}`
  - Lista envelopes de um orçamento
  - Retorna: Array de envelopes com limite, saldo atual e disponível
  - Requer autorização no orçamento

### Mutations (Escrita)

- `POST /envelope/create-envelope`
  - Cria um novo envelope
  - Body: `{ name, monthlyLimit, budgetId, categoryId }`
  - Requer autorização no orçamento

- `POST /envelope/update-envelope`
  - Atualiza nome ou limite do envelope
  - Body: `{ envelopeId, name?, monthlyLimit? }`
  - Requer autorização no orçamento

- `POST /envelope/delete-envelope`
  - Soft delete de envelope
  - Body: `{ envelopeId }`
  - Requer autorização no orçamento

---

## 🏦 Contas (Account)

### Queries (Leitura)

- `GET /accounts?budgetId={budgetId}`
  - Lista contas de um orçamento
  - Retorna: Array de contas com saldo atual
  - Requer autorização no orçamento

### Mutations (Escrita)

- `POST /account/create-account`
  - Cadastra nova conta com saldo inicial
  - Body: `{ name, type, initialBalance, budgetId }`
  - Tipos: CHECKING, SAVINGS, CASH, DIGITAL_WALLET, OTHER
  - Requer autorização no orçamento

- `POST /account/update-account`
  - Atualiza nome ou tipo da conta
  - Body: `{ accountId, name?, type? }`
  - Requer autorização no orçamento

- `POST /account/reconcile-account`
  - Reconcilia saldo da conta (ajuste manual)
  - Body: `{ accountId, amount, justification }`
  - Requer autorização no orçamento

- `POST /account/transfer-between-accounts`
  - Transfere saldo entre contas do mesmo orçamento
  - Body: `{ fromAccountId, toAccountId, amount }`
  - Requer autorização no orçamento

- `POST /account/delete-account`
  - Soft delete de conta
  - Body: `{ accountId }`
  - Valida dependências (transações)
  - Requer autorização no orçamento

---

## 💸 Transações (Transaction)

### Queries (Leitura)

- `GET /transactions?budgetId={budgetId}&accountId={accountId}&from={date}&to={date}&status={status}&type={type}`
  - Lista transações com filtros:
    - `budgetId`: Orçamento
    - `accountId`: Conta
    - `from`, `to`: Período de datas
    - `status`: SCHEDULED, COMPLETED, LATE, CANCELED
    - `type`: INCOME, EXPENSE, TRANSFER
  - Requer autorização no orçamento

### Mutations (Escrita)

- `POST /transaction/create-transaction`
  - Cria nova transação
  - Body: `{ description, amount, type, transactionDate, categoryId, budgetId, accountId, status?, creditCardId? }`
  - Status padrão: SCHEDULED
  - Requer autorização no orçamento

- `POST /transaction/update-transaction`
  - Atualiza dados da transação (apenas se SCHEDULED)
  - Body: `{ transactionId, description?, amount?, type?, accountId?, categoryId?, transactionDate? }`
  - Requer autorização no orçamento

- `POST /transaction/execute-transaction`
  - Marca transação como COMPLETED e atualiza saldos
  - Body: `{ transactionId }`
  - Requer autorização no orçamento

- `POST /transaction/cancel-transaction`
  - Cancela transação agendada
  - Body: `{ transactionId, reason }`
  - Requer autorização no orçamento

- `POST /transaction/delete-transaction`
  - Soft delete de transação
  - Body: `{ transactionId }`
  - Requer autorização no orçamento

---

## 🔐 Autenticação e Autorização

- **Autenticação**: JWT via Firebase Authentication
  - Header: `Authorization: Bearer <token>`
  - Middleware global valida token (opcional via `AUTH_REQUIRED` env)

- **Autorização**: Baseada em orçamento
  - Usuário deve ser owner ou participante do orçamento
  - Middleware `budget-access-middleware` valida acesso
  - Endpoint `/me` retorna informações do usuário autenticado  

---

## 🧠 Metadados Estruturados para IA/RAG

```yaml
document_type: "backend_api_endpoints"
domain: "personal_finance"
audience: ["backend_developers", "frontend_developers"]
complexity: "intermediate"
tags:
  - "api"
  - "rest"
  - "budgets"
  - "transactions"
  - "accounts"
ai_context: "REST API endpoints for the simplified financial control system core resources"
related_docs:
  - "domain-model.md"
  - "../../schemas/entities.yaml"
  - "../../business/use-cases.md"
last_updated: "2025-11-26"
```


