---
title: "Modelo de Domínio - Núcleo Financeiro"
version: "0.1.0"
status: "draft"
last_updated: "2025-11-26"
document_type: "backend_domain_model"
domain: "personal_finance"
tags:
  - "domain_model"
  - "backend"
  - "financial_core"
---

# Modelo de Domínio - Núcleo Financeiro

---

## Agregados Principais

### `Budget` (Orçamento)

**Atributos:**
- `id` (EntityId)
- `name` (EntityName)
- `ownerId` (EntityId) - ID do usuário proprietário
- `participants` (BudgetParticipants) - Lista de IDs de participantes
- `type` (BudgetType) - PERSONAL ou SHARED
- `createdAt`, `updatedAt`
- `isDeleted` (soft delete)

**Comportamentos:**
- `addParticipant(userId)` - Adiciona participante (apenas se SHARED)
- `removeParticipant(userId)` - Remove participante (não pode remover owner)
- `isParticipant(userId)` - Verifica se usuário tem acesso
- `update({ name })` - Atualiza nome
- `delete()` - Soft delete

**Regras de Negócio:**
- Orçamentos SHARED permitem múltiplos participantes
- Orçamentos PERSONAL são apenas do owner
- Owner não pode ser removido dos participantes
- Participantes só podem ser adicionados em orçamentos SHARED

**Relacionamentos:**
- 1:N com `Envelope`  
- 1:N com `Transaction`  
- 1:N com `Account` (contas vinculadas ao orçamento)

### `Category` (Categoria)

**Atributos:**
- `id` (EntityId)
- `name` (EntityName)
- `type` (CategoryType) - ESSENTIAL, LIFESTYLE, PRIORITY_FINANCIAL
- `createdAt`, `updatedAt`
- `isDeleted` (soft delete)

**Comportamentos:**
- `update({ name, type })` - Atualiza categoria
- `delete()` - Soft delete (verifica se está em uso)

**Regras de Negócio:**
- Não pode ser deletada se houver transações ou envelopes associados
- Categorias são globais (não vinculadas a orçamento específico)

### `Envelope`

**Atributos:**
- `id` (EntityId)
- `name` (EntityName)
- `budgetId` (EntityId)
- `categoryId` (EntityId)
- `monthlyLimit` (EnvelopeLimit) - Limite mensal em centavos
- `currentBalance` (EnvelopeBalance) - Saldo atual (calculado)
- `createdAt`, `updatedAt`
- `isDeleted` (soft delete)

**Comportamentos:**
- `updateName(name)` - Atualiza nome
- `updateLimit(limit)` - Atualiza limite mensal
- `addAmount(amount)` - Adiciona ao saldo (usado por transações)
- `removeAmount(amount)` - Remove do saldo
- `delete()` - Soft delete

**Regras de Negócio:**
- Limite não pode ser negativo
- Saldo é calculado baseado em transações COMPLETED da categoria no período
- Não permite estouro (validação de limite)

### `Account` (Conta)

**Atributos:**
- `id` (EntityId)
- `name` (EntityName)
- `type` (AccountType) - CHECKING, SAVINGS, CASH, DIGITAL_WALLET, OTHER
- `initialBalance` (MoneyVo) - Saldo inicial em centavos
- `currentBalance` (MoneyVo) - Saldo atual (calculado)
- `budgetId` (EntityId) - Orçamento ao qual pertence
- `createdAt`, `updatedAt`
- `isDeleted` (soft delete)

**Comportamentos:**
- `update({ name, type })` - Atualiza conta
- `reconcile(amount, justification)` - Reconcilia saldo
- `delete()` - Soft delete (verifica dependências)

**Regras de Negócio:**
- Saldo atual = saldo inicial + soma de transações COMPLETED
- Transferências entre contas devem ser do mesmo orçamento
- Não permite saldo negativo (exceto em casos específicos de reconciliação)

### `Transaction` (Transação)

**Atributos:**
- `id` (EntityId)
- `description` (TransactionDescription)
- `amount` (MoneyVo) - Valor em centavos
- `type` (TransactionType) - INCOME, EXPENSE, TRANSFER
- `transactionDate` (Date) - Data da transação
- `categoryId` (EntityId)
- `budgetId` (EntityId)
- `accountId` (EntityId) - Conta principal (origem para EXPENSE, destino para INCOME)
- `status` (TransactionStatus) - SCHEDULED, COMPLETED, LATE, CANCELED
- `creditCardId` (EntityId, opcional) - Para transações de cartão
- `cancellationReason` (CancellationReason, opcional)
- `cancelledAt` (Date, opcional)
- `createdAt`, `updatedAt`
- `isDeleted` (soft delete)

**Comportamentos:**
- `execute()` - Marca como COMPLETED e atualiza saldos
- `cancel(reason)` - Cancela transação agendada
- `update({ description, amount, type, accountId, categoryId, transactionDate })` - Atualiza (apenas se SCHEDULED)
- `delete()` - Soft delete

**Regras de Negócio:**
- Transações COMPLETED afetam saldos de contas e envelopes
- Transações SCHEDULED não afetam saldos até serem executadas
- Status LATE é atribuído automaticamente quando data passou e status ainda é SCHEDULED
- Apenas transações SCHEDULED podem ser canceladas ou atualizadas
- Transações COMPLETED não podem ser alteradas (apenas deletadas)  

---

## Regras de Negócio Essenciais

### **Envelopes**
- Limite mensal não pode ser negativo
- Saldo atual é calculado dinamicamente baseado em transações COMPLETED:
  - Do orçamento correspondente
  - Da categoria do envelope
  - No período atual (mês/ano)
- Não permite estouro de limite (validação antes de adicionar transação)

### **Transações**
- **EXPENSE**: Diminui saldo da conta de origem e do envelope da categoria
- **INCOME**: Aumenta saldo da conta de destino
- **TRANSFER**: Move saldo entre contas (mesmo orçamento)
- Status **LATE** é atribuído automaticamente quando:
  - Status ainda é SCHEDULED
  - Data da transação é anterior à data atual
- Apenas transações SCHEDULED podem ser:
  - Canceladas
  - Atualizadas
- Transações COMPLETED não podem ser alteradas (apenas deletadas)

### **Contas**
- Saldo atual = saldo inicial + soma de transações COMPLETED
- Transferências devem ser entre contas do mesmo orçamento
- Reconciliação permite ajustar saldo quando há divergências com extrato bancário

### **Orçamentos**
- Orçamentos SHARED permitem múltiplos participantes
- Apenas owner e participantes podem acessar orçamento
- Owner não pode ser removido dos participantes

### **Categorias**
- Não podem ser deletadas se houver:
  - Transações associadas
  - Envelopes associados

---

## Value Objects

O domínio utiliza Value Objects para garantir invariantes:

- **EntityId**: Identificador único (UUID)
- **EntityName**: Nome de entidade com validações
- **MoneyVo**: Valores monetários em centavos (inteiro)
- **EnvelopeLimit**: Limite de envelope (não negativo)
- **EnvelopeBalance**: Saldo de envelope
- **TransactionType**: Tipo de transação (INCOME, EXPENSE, TRANSFER)
- **TransactionStatus**: Status de transação (SCHEDULED, COMPLETED, LATE, CANCELED)
- **AccountType**: Tipo de conta
- **CategoryType**: Tipo de categoria
- **BudgetType**: Tipo de orçamento (PERSONAL, SHARED)

---

## Domain Services

Serviços de domínio para operações que envolvem múltiplos agregados:

- **TransferBetweenAccountsDomainService**: Orquestra transferências entre contas
- **TransferBetweenEnvelopesService**: Orquestra transferências entre envelopes
- **PayCreditCardBillDomainService**: Processa pagamento de fatura de cartão
- **GoalReservationDomainService**: Gerencia reservas de valores para metas

> **Nota**: Alguns domain services (como `PayCreditCardBillDomainService` e `GoalReservationDomainService`) referem-se a funcionalidades que não estão no escopo simplificado desta versão.  

---

## 🧠 Metadados Estruturados para IA/RAG

```yaml
document_type: "backend_domain_model"
domain: "personal_finance"
audience: ["backend_developers", "software_architects"]
complexity: "intermediate"
tags:
  - "domain_model"
  - "budgets"
  - "transactions"
  - "accounts"
  - "envelopes"
ai_context: "Backend domain model for the simplified financial control system; entities and main business rules"
related_docs:
  - "../../business/core-concepts.md"
  - "overview.md"
  - "api-endpoints.md"
  - "../../schemas/entities.yaml"
last_updated: "2025-11-26"
```


