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

- **Linguagem/Runtime:** Node.js com TypeScript (strict mode)
- **Framework HTTP:** Express 5.x
- **Banco de Dados:** PostgreSQL (relacional, adequado ao domínio financeiro)
- **ORM/Migrations:** node-pg-migrate para migrações
- **Arquitetura:** Clean Architecture + DDD + CQRS
- **Validação:** Zod para validação de DTOs
- **Documentação API:** Swagger/OpenAPI (swagger-ui-express)
- **Observabilidade:**
  - Azure Application Insights (opcional)
  - Prometheus metrics (prom-client)
  - Logging estruturado
- **Estilo de API:** REST JSON com separação CQRS:
  - **Mutations (Commands):** POST, PUT, DELETE
  - **Queries (Read):** GET otimizado
  - Recursos do núcleo financeiro:
    - `/budgets`
    - `/categories`
    - `/envelopes`
    - `/transactions`
    - `/accounts`

---

## 📦 Comunicação Frontend ↔ Backend

- **Formato:** JSON sobre HTTP/HTTPS  
- **Autenticação:** JWT via Firebase Authentication (SPA flow)
  - Validação via JWKS URI
  - Middleware de autenticação global (opcional via env)
  - Autorização baseada em orçamento (BudgetAuthorizationService)
- **Contratos:** DTOs versionados e documentados em `schemas/entities.yaml`
- **CORS:** Configurado para permitir requisições do frontend  

---

## 🧪 Testes

- **Frontend:**
  - Testes unitários de componentes e serviços
  
- **Backend:**
  - **Testes Unitários** (`.spec.ts`):
    - Agregados de domínio (regras de negócio)
    - Value Objects
    - Use Cases
    - Query Handlers
    - Domain Services
  - **Testes de Integração** (`.test.ts`):
    - Composition Roots
    - Repositórios
    - DAOs
    - Fluxos end-to-end por agregado
  - **Testes E2E** (`.e2e.test.ts`):
    - Endpoints HTTP completos
    - Autenticação e autorização
    - Fluxos de negócio completos
  - **Ferramentas:**
    - Jest como framework de testes
    - Testcontainers para PostgreSQL em testes
    - Supertest para testes HTTP
    - Cobertura de código via Jest  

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


