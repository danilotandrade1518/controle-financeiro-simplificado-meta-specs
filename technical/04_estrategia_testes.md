---
title: "Estratégia de Testes - Controle Financeiro Simplificado"
version: "0.1.0"
status: "draft"
last_updated: "2025-11-26"
document_type: "technical_testing_strategy"
domain: "personal_finance"
tags:
  - "testing"
  - "quality"
---

# ✅ Estratégia de Testes

---

## Objetivo

Garantir que o **núcleo financeiro** (orçamentos, categorias, envelopes, transações, contas) se comporte de forma correta e previsível, com uma estratégia de testes simples e focada.

---

## Níveis de Teste

- **Testes de Domínio (Backend)**
  - Regras de negócio de:
    - Criação e atualização de orçamentos  
    - Cálculo de uso de envelopes  
    - Cálculo de saldos de contas  
    - Classificação de transações (realizada, agendada, atrasada)  
  - Preferencialmente puros (sem dependência de infraestrutura).  

- **Testes de API (Backend)**
  - Testar endpoints REST principais:
    - `/budgets`, `/envelopes`, `/transactions`, `/accounts`  
  - Foco em:
    - Validação de entrada  
    - Códigos de status HTTP  
    - Estrutura dos DTOs retornados  

- **Testes de UI (Frontend)**
  - Testes unitários em:
    - Componentes de listagem (orçamentos, transações, contas)  
    - Forms de criação/edição  
  - Verificar:
    - Renderização correta de dados  
    - Validações de formulário no cliente  

---

## Prioridades

- Regras que envolvem **dinheiro e saldo** são sempre prioridade máxima.  
- Fluxos principais de usuário:
  - Criar orçamento  
  - Definir envelopes  
  - Lançar transações em diferentes datas  
  - Ver saldo de contas e uso de envelopes  

---

## 🧠 Metadados Estruturados para IA/RAG

```yaml
document_type: "technical_testing_strategy"
domain: "personal_finance"
audience: ["developers", "qa_engineers"]
complexity: "basic"
tags:
  - "testing"
  - "quality"
  - "core_financial_management"
ai_context: "Testing strategy focused on the financial core domain rules of the simplified system"
related_docs:
  - "./03_stack_tecnologico.md"
  - "./backend-architecture/domain-model.md"
last_updated: "2025-11-26"
```


