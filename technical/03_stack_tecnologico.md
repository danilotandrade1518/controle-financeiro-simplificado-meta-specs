---
title: "Stack Tecnológico - Controle Financeiro Simplificado"
version: "0.1.0"
status: "draft"
last_updated: "2025-11-26"
document_type: "technical_stack"
domain: "personal_finance"
tags:
  - "stack"
  - "frontend"
  - "backend"
---

# 🧱 Stack Tecnológico

---

## 🌐 Frontend

- **Framework:** Angular (versão atual LTS à época do projeto)  
- **Linguagem:** TypeScript com `strict` ativado  
- **Estilo:** CSS/SCSS modularizado + Design System simples (botões, inputs, cards, tabelas)  
- **Arquitetura:** Feature-based (features para Orçamentos, Transações, Contas etc.)  
- **Estado:** Signals ou equivalente reativo leve, evitando sobrecarga desnecessária  

---

## 🧮 Backend

- **Linguagem/Runtime:** Node.js com TypeScript
- **Banco de Dados:** PostgreSQL (relacional, adequado ao domínio financeiro)  
- **Estilo de API:** REST JSON simples, focado em recursos do núcleo financeiro:
  - `/budgets`
  - `/categories`
  - `/envelopes`
  - `/transactions`
  - `/accounts`  

---

## 📦 Comunicação Frontend ↔ Backend

- **Formato:** JSON sobre HTTP/HTTPS  
- **Autenticação:** Bearer Token (JWT) ou provedor gerenciado (ex: Firebase Auth) em camada fina  
- **Contratos:** DTOs versionados e documentados em `schemas/entities.yaml`  

---

## 🧪 Testes

- Frontend:
  - Testes unitários de componentes e serviços  
- Backend:
  - Testes de unidade para regras de domínio (orçamentos, envelopes, transações, contas)  
  - Testes de integração básicos por endpoint crítico  

---

## 🧠 Metadados Estruturados para IA/RAG

```yaml
document_type: "technical_stack"
domain: "personal_finance"
audience: ["developers", "devops_engineers"]
complexity: "basic"
tags:
  - "stack"
  - "frontend"
  - "backend"
ai_context: "High-level technology stack for the simplified financial control system"
related_docs:
  - "./index.md"
  - "./backend-architecture/overview.md"
  - "./frontend-architecture/overview.md"
last_updated: "2025-11-26"
```


