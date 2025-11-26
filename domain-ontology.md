---
title: "Ontologia de Domínio - Núcleo Financeiro"
version: "0.1.0"
status: "draft"
last_updated: "2025-11-26"
document_type: "domain_ontology"
domain: "personal_finance"
tags:
  - "ontology"
  - "domain"
---

# 🧬 Ontologia de Domínio - Núcleo Financeiro

---

## Entidades e Relações (Visão Conceitual)

- **Usuário**
  - Possui → **Orçamentos**  
  - Possui → **Contas**  

- **Orçamento**
  - Agrupa → **Categorias**  
  - Agrupa → **Envelopes**  
  - Agrupa → **Transações**  

- **Categoria**
  - Classifica → **Transações**  
  - É usada em → **Envelopes**  

- **Envelope**
  - Pertence a → **Orçamento**  
  - Está ligado a → **Categoria**  
  - Controla → limite de gastos em **Transações** daquela categoria no período.  

- **Conta**
  - É afetada por → **Transações**  
  - Possui → histórico de movimentações (transações)  

- **Transação**
  - Pertence a → **Orçamento**  
  - Está em → **Categoria**  
  - Afeta → uma ou mais **Contas**  

---

## Representação Simplificada

```text
Usuário
  ├── Orçamentos
  │     ├── Categorias
  │     ├── Envelopes
  │     └── Transações
  └── Contas

Transação
  ├── pertence a Orçamento
  ├── tem Categoria
  └── movimenta Conta(s)
```

---

## 🧠 Metadados Estruturados para IA/RAG

```yaml
document_type: "domain_ontology"
domain: "personal_finance"
audience: ["developers", "software_architects", "business_analysts"]
complexity: "intermediate"
tags:
  - "ontology"
  - "domain"
  - "relationships"
ai_context: "Conceptual ontology describing entities and relationships in the simplified financial control system"
related_docs:
  - "./domain-glossary.md"
  - "./business/core-concepts.md"
  - "./technical/backend-architecture/domain-model.md"
last_updated: "2025-11-26"
```


