---
title: "Arquitetura Frontend - Visão Geral"
version: "0.1.0"
status: "draft"
last_updated: "2025-11-26"
document_type: "frontend_architecture_overview"
domain: "personal_finance"
tags:
  - "frontend"
  - "architecture"
---

# Arquitetura Frontend - Visão Geral

---

## 🎯 Objetivo

Entregar uma interface simples para:

- Criar e gerenciar orçamentos  
- Definir categorias e envelopes  
- Lançar e consultar transações (passado/presente/futuro)  
- Visualizar saldos de contas  

---

## 🧱 Organização por Features

Estrutura sugerida (conceitual):

- `features/budgets`  
- `features/categories`  
- `features/envelopes`  
- `features/transactions`  
- `features/accounts`  

Cada feature contém:

- Componentes de UI (lista, formulário, detalhes).  
- Serviço para consumo da API REST correspondente.  
- Modelo de dados baseado diretamente nos DTOs da API.  

---

## 🔄 Fluxo de Dados

1. Usuário interage com um componente de UI (por exemplo, formulário de transação).  
2. O componente chama o serviço da feature (`TransactionsService`).  
3. O serviço chama o endpoint REST correspondente (`/transactions`).  
4. A resposta é mapeada para o estado local (signals/observables).  
5. A UI é re-renderizada com base nesse estado.  

---

## 🧠 Metadados Estruturados para IA/RAG

```yaml
document_type: "frontend_architecture_overview"
domain: "personal_finance"
audience: ["frontend_developers"]
complexity: "basic"
tags:
  - "frontend"
  - "architecture"
  - "feature_based"
ai_context: "High-level frontend architecture for the simplified financial control system, organized by financial core features"
related_docs:
  - "index.md"
  - "../03_stack_tecnologico.md"
  - "../../business/core-concepts.md"
last_updated: "2025-11-26"
```


