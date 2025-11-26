---
title: "Controle Financeiro Simplificado - Meta Specs"
version: "0.1.0"
status: "draft"
last_updated: "2025-11-26"
document_type: "root_index"
domain: "personal_finance"
tags:
  - "meta_specs"
  - "rag_optimized"
  - "core_financial_management"
---

# 📚 Controle Financeiro Simplificado - Documentação Baseada em Meta Specs

Este repositório define a documentação de **produto** e **técnica** para um sistema de **controle financeiro simplificado**, focado exclusivamente no **núcleo financeiro**:

- Orçamentos  
- Categorias  
- Envelopes  
- Transações (passado, presente, futuro)  
- Contas  

> **Importante:** Não há gestão de cartões de crédito, faturas ou funcionalidades de colaboração/compartilhamento nesta versão.

---

## 🧭 Navegação Principal

- [Visão de Negócio (`business/index.md`)](business/index.md)
- [Visão Técnica (`technical/index.md`)](technical/index.md)
- [Glossário de Domínio (`domain-glossary.md`)](domain-glossary.md)
- [Ontologia de Domínio (`domain-ontology.md`)](domain-ontology.md)

---

## 🔍 Otimização para RAG

Toda a documentação segue um padrão consistente de:

- **Front matter YAML** no topo de cada arquivo (para indexação rápida).
- Bloco de **“Metadados Estruturados para IA/RAG”** em YAML dentro do conteúdo.
- **Links cruzados** entre documentos (`index.md` em cada pasta).

Isso facilita:

- Recuperação semântica (RAG) por tipo de documento, domínio e tags.
- Geração de código guiada por conceitos de negócio bem definidos.

---

## 🗂 Estrutura de Pastas

- `business/` – Documentos de **produto/negócio**  
- `technical/` – Documentos de **arquitetura e padrões técnicos**  
- `schemas/` – Esquemas de entidades (DTOs, contratos, etc.)  

---

## 👣 Próximos Passos

1. Ler a visão de negócio em [`business/index.md`](business/index.md).  
2. Explorar os conceitos centrais do domínio em [`business/core-concepts.md`](business/core-concepts.md).  
3. Ver a visão técnica em alto nível em [`technical/index.md`](technical/index.md).  


