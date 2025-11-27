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

## 🏗️ Padrão Arquitetural

O backend segue os princípios de **Clean Architecture** combinado com **Domain-Driven Design (DDD)** e **CQRS** (Command Query Responsibility Segregation):

- **Separação de responsabilidades**: Camadas bem definidas com dependências unidirecionais (camadas externas dependem das internas)
- **DDD**: Agregados de domínio encapsulam regras de negócio e invariantes
- **CQRS**: Separação entre comandos (mutations) e queries (leitura), permitindo otimizações independentes

---

## 🧱 Estrutura de Camadas

### **Camada de Interface (Interface/HTTP)**
- **Responsabilidade**: Adaptação de protocolos externos (HTTP/REST)
- **Componentes**:
  - Controllers HTTP (mapeiam requisições para DTOs)
  - Middlewares (autenticação, validação)
  - Adapters de servidor HTTP (Express)
  - Mappers (conversão entre DTOs e objetos de domínio)

### **Camada de Aplicação (Application)**
- **Responsabilidade**: Orquestração de casos de uso e coordenação entre camadas
- **Componentes**:
  - **Use Cases (Commands)**: Operações de escrita (criar, atualizar, deletar)
  - **Query Handlers**: Operações de leitura otimizadas
  - **Services**: Serviços de aplicação (autorização, agendamento)
  - **Contracts**: Interfaces de repositórios e DAOs

### **Camada de Domínio (Domain)**
- **Responsabilidade**: Regras de negócio e lógica central do sistema
- **Componentes**:
  - **Agregados**: `Budget`, `Category`, `Envelope`, `Transaction`, `Account`
  - **Value Objects**: Tipos imutáveis que encapsulam validações (ex: `MoneyVo`, `EntityId`)
  - **Domain Services**: Serviços de domínio para operações que envolvem múltiplos agregados
  - **Domain Errors**: Erros específicos do domínio

### **Camada de Infraestrutura (Infrastructure)**
- **Responsabilidade**: Implementações técnicas e integrações externas
- **Componentes**:
  - **Repositórios**: Implementações de persistência em PostgreSQL
  - **DAOs**: Acesso direto aos dados para queries complexas
  - **Adapters**: Adaptadores de conexão com banco de dados
  - **Auth**: Validação de JWT e criação de princípios de segurança

### **Camada de Composição (Main/Composition)**
- **Responsabilidade**: Injeção de dependências e configuração do sistema
- **Componentes**:
  - **Composition Roots**: Por agregado (ex: `BudgetCompositionRoot`, `AccountCompositionRoot`)
  - **Factories**: Fábricas de use cases e handlers
  - **Route Registries**: Registro de rotas HTTP (mutations e queries)

---

## 🔄 Fluxo de Dados

### **Fluxo de Comando (Mutation)**
1. Cliente chama endpoint HTTP (POST/PUT/DELETE)
2. Controller valida e mapeia requisição para DTO
3. Composition Root instancia Use Case com dependências
4. Use Case orquestra:
   - Busca agregado via Repository
   - Invoca métodos do agregado (aplicando regras de negócio)
   - Persiste mudanças via Repository/Unit of Work
5. Controller mapeia resultado para resposta HTTP

### **Fluxo de Query (Leitura)**
1. Cliente chama endpoint HTTP (GET)
2. Controller mapeia parâmetros para DTO de query
3. Composition Root instancia Query Handler
4. Query Handler executa query otimizada via DAO
5. Controller mapeia resultado para resposta HTTP

---

## 📦 Agregados Principais

### **Budget (Orçamento)**
- Gerencia orçamentos pessoais e compartilhados
- Controla participantes e autorização de acesso
- Tipos: PERSONAL, SHARED

### **Account (Conta)**
- Representa contas bancárias e carteiras
- Gerencia saldos e transferências entre contas
- Tipos: CHECKING, SAVINGS, CASH, DIGITAL_WALLET, OTHER

### **Category (Categoria)**
- Classifica transações
- Tipos: ESSENTIAL, LIFESTYLE, PRIORITY_FINANCIAL

### **Envelope (Envelope)**
- Define limites de gasto por categoria em um orçamento
- Calcula saldo disponível baseado em transações

### **Transaction (Transação)**
- Registra receitas, despesas e transferências
- Status: SCHEDULED, COMPLETED, LATE, CANCELED
- Suporta transações agendadas e retroativas

> **Nota**: O código também implementa `Goal` (Metas) e `CreditCard`/`CreditCardBill` (Cartões de Crédito), mas essas funcionalidades **não estão no escopo da versão simplificada** documentada aqui.  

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


