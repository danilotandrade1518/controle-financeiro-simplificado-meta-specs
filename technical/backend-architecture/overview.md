---
title: "Arquitetura Backend - Visão Geral"
version: "0.1.0"
status: "draft"
last_updated: "2025-11-26"
document_type: "backend_architecture_overview"
domain: "personal_finance"
tags:
  - "backend"
  - "architecture"
---

# Arquitetura Backend - Visão Geral

---

## 🎯 Objetivo

Fornecer uma API simples e consistente para o núcleo financeiro:

- Orçamentos  
- Categorias  
- Envelopes  
- Transações  
- Contas  

---

## 🧱 Camadas Principais

- **Camada de Aplicação (API)**
  - Endpoints HTTP REST.
  - Autenticação e autorização (quando aplicável).
  - Mapeamento de DTOs de entrada/saída.

- **Camada de Domínio**
  - Entidades e agregados:
    - `Budget`, `Category`, `Envelope`, `Transaction`, `Account`.  
  - Regras de negócio:
    - Validação de limites de envelopes.  
    - Cálculo de saldos de contas.  
    - Cálculo de uso de orçamento.  
    - Classificação de status de transações (realizada, agendada, atrasada).  

- **Camada de Infraestrutura**
  - Persistência em PostgreSQL.
  - Repositórios por agregado (ex: `BudgetRepository`, `TransactionRepository`).  

---

## 🔄 Fluxo de Dados Resumido

1. Cliente (frontend) chama um endpoint REST.  
2. Controller valida a requisição e converte para DTO de comando/consulta.  
3. Serviço de aplicação orquestra chamadas ao domínio e repositórios.  
4. Entidades de domínio aplicam regras de negócio.  
5. Resultado é convertido em DTO de resposta e retornado em JSON.  

---

## 🧠 Metadados Estruturados para IA/RAG

```yaml
document_type: "backend_architecture_overview"
domain: "personal_finance"
audience: ["backend_developers", 'software_architects']
complexity: "intermediate"
tags:
  - "backend"
  - "architecture"
  - "domain_model"
ai_context: "High-level backend architecture overview for the simplified financial control system"
related_docs:
  - "domain-model.md"
  - "api-endpoints.md"
  - "../../business/core-concepts.md"
last_updated: "2025-11-26"
```


