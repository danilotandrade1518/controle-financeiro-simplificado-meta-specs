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

## Orçamentos (`/budgets`)

- `GET /budgets`
  - Lista orçamentos do usuário autenticado.  

- `POST /budgets`
  - Cria um novo orçamento.  

- `GET /budgets/{id}`
  - Detalhes de um orçamento, incluindo envelopes agregados (opcional).  

- `PUT /budgets/{id}`
  - Atualiza atributos básicos (nome, descrição, status).  

- `DELETE /budgets/{id}`
  - Arquiva ou remove um orçamento (regra de negócio a definir).  

---

## Categorias (`/categories`)

- `GET /categories`
  - Lista categorias disponíveis (globais e/ou por orçamento).  

- `POST /categories`
  - Cria nova categoria.  

- `PUT /categories/{id}`
  - Atualiza nome/tipo da categoria.  

- `DELETE /categories/{id}`
  - Remove categoria, com regras de migração de transações se necessário.  

---

## Envelopes (`/envelopes`)

- `GET /envelopes?budgetId={budgetId}&period={period}`
  - Lista envelopes de um orçamento em determinado período.  

- `POST /envelopes`
  - Cria um novo envelope (categoria + limite + período).  

- `PUT /envelopes/{id}`
  - Atualiza limite ou período do envelope.  

- `DELETE /envelopes/{id}`
  - Remove envelope (decisão de como tratar histórico de transações).  

---

## Contas (`/accounts`)

- `GET /accounts`
  - Lista contas do usuário.  

- `POST /accounts`
  - Cadastra nova conta com saldo inicial.  

- `GET /accounts/{id}`
  - Detalhes da conta e, opcionalmente, resumo das transações ligadas a ela.  

- `PUT /accounts/{id}`
  - Atualiza nome, tipo ou dados cadastrais.  

- `DELETE /accounts/{id}`
  - Remove conta (regra de negócio de migração/transações a definir).  

---

## Transações (`/transactions`)

- `GET /transactions?budgetId=&accountId=&from=&to=&status=&type=`
  - Lista transações com filtros por:
    - Orçamento  
    - Conta  
    - Período de datas  
    - Status  
    - Tipo (INCOME, EXPENSE, TRANSFER)  

- `POST /transactions`
  - Cria nova transação.  

- `GET /transactions/{id}`
  - Detalha uma transação específica.  

- `PUT /transactions/{id}`
  - Atualiza dados da transação (data, valor, status etc.).  

- `DELETE /transactions/{id}`
  - Cancela ou remove transação (regra a definir conforme tipo/status).  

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


