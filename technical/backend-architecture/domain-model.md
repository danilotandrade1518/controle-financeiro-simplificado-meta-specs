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

## Entidades Principais

### `Budget` (Orçamento)

- `id`  
- `name`  
- `description` (opcional)  
- `period` (ex: mês/ano de referência, quando aplicável)  
- Relacionamentos:
  - 1:N com `Envelope`  
  - 1:N com `Transaction`  

### `Category` (Categoria)

- `id`  
- `name`  
- `type` (ex: ESSENTIAL, LIFESTYLE, PRIORITY_FINANCIAL)  
- Pode ser global ou vinculada a um orçamento, conforme decisão de implementação.  

### `Envelope`

- `id`  
- `budgetId`  
- `categoryId`  
- `period` (ex: ano/mês)  
- `limitAmount`  
- Campos derivados (não persistidos ou calculados):
  - `spentAmount` (soma das transações daquela categoria no período)  
  - `availableAmount` = `limitAmount - spentAmount`  

### `Account` (Conta)

- `id`  
- `name`  
- `type` (CHECKING, SAVINGS, CASH, DIGITAL_WALLET, OTHER)  
- `initialBalance`  
- `currentBalance` (pode ser derivado de transações)  

### `Transaction` (Transação)

- `id`  
- `budgetId`  
- `categoryId`  
- `accountFromId` (opcional, para saídas/transferências)  
- `accountToId` (opcional, para entradas/transferências)  
- `type` (INCOME, EXPENSE, TRANSFER)  
- `amount`  
- `date`  
- `status` (SCHEDULED, COMPLETED, LATE, CANCELED)  
- `description` (opcional)  

---

## Regras de Negócio Essenciais

- **Envelopes**
  - Não permitir valores negativos de `limitAmount`.  
  - Calcular `spentAmount` considerando apenas transações:
    - Do orçamento correspondente  
    - Da categoria do envelope  
    - Dentro do período daquele envelope  
    - Com status `COMPLETED`  

- **Transações**
  - Uma transação do tipo `EXPENSE` deve diminuir o saldo da conta de origem.  
  - Uma transação do tipo `INCOME` deve aumentar o saldo da conta de destino.  
  - Uma transação do tipo `TRANSFER` move saldo entre contas.  
  - Status `LATE` é atribuído quando:
    - `status` ainda não é `COMPLETED`  
    - `date` é anterior à data atual  

- **Contas**
  - A soma de todas as transações realizadas relacionadas à conta, somada ao `initialBalance`, deve bater com o `currentBalance`.  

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


