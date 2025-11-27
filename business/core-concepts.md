---
title: "Core Concepts - Núcleo Financeiro"
version: "0.1.0"
status: "draft"
last_updated: "2025-11-26"
document_type: "business_concepts"
domain: "personal_finance"
tags:
  - "core_concepts"
  - "financial_domain"
  - "budgets"
  - "transactions"
  - "accounts"
---

# Core Concepts - Conceitos Centrais do Núcleo Financeiro

---

## 🧭 Conceitos Fundamentais

### 💡 Orçamento (Budget)

- Agrupamento de finanças com um objetivo ou contexto comum.  
- Exemplos: **“Casa”**, **“Pessoal”**, **“Negócios”**, **“Viagem”**.  
- Cada orçamento possui:
  - Categorias associadas  
  - Envelopes (limites por categoria)  
  - Transações  
  - Um resumo de saldo (derivado das contas + transações)  

### 🗂️ Categorias

- Classificam receitas e despesas para facilitar análise.  
- Modelo simples (inspirado no 50-30-20, mas sem impor a regra):
  - **Essenciais** (moradia, alimentação, transporte, contas fixas)  
  - **Estilo de vida** (lazer, assinaturas, restaurantes)  
  - **Prioridades financeiras** (reserva, investimentos, dívidas)  
- O usuário pode criar novas categorias conforme necessidade.  

### 💰 Envelopes (Budget Envelopes)

- Representam **limites de gasto por categoria** dentro de um orçamento e período (ex: mês atual).  
- Funcionam como “sub-limites” do orçamento:
  - Ex: Orçamento “Casa” com total de R$ 5.000/mês  
    - Envelope “Mercado”: R$ 1.500  
    - Envelope “Aluguel”: R$ 2.000  
    - Envelope “Contas Fixas”: R$ 1.000  
- Permitem:
  - Ver rapidamente **quanto já foi gasto** em cada envelope  
  - Saber **quanto ainda pode ser gasto** em cada categoria  
  - Identificar **estouros** (gasto > limite definido)  

### 💸 Transações (Transactions)

- São os registros de entradas e saídas de dinheiro no sistema.  
- Sempre associadas a:
  - Um orçamento  
  - Uma categoria  
  - Uma conta (origem/destino)  
  - Uma data  
- Tipos:
  - **Receita** (entrada)  
  - **Despesa** (saída)  
  - **Transferência** (entre contas)  
- Status:
  - **Realizada**: já aconteceu e impacta o saldo atual  
  - **Agendada**: data futura, usada para planejamento  
  - **Atrasada**: data passada, ainda não marcada como realizada  
  - **Cancelada**: transação agendada que não irá mais ocorrer  

#### ⏱️ Flexibilidade Temporal

- O sistema permite transações com:
  - Data passada (lançamentos retroativos)  
  - Data atual  
  - Data futura (planejamento)  
- Isso permite:
  - Conciliação com extratos bancários  
  - Lançamento de gastos esquecidos  
  - Planejamento de contas futuras e receitas previstas  

### 🏦 Contas (Accounts)

- Representam **onde o dinheiro está fisicamente**:
  - Conta corrente  
  - Conta poupança  
  - Carteira física  
  - Carteiras digitais (PIX, carteiras pré-pagas etc.)  
  - Outras contas personalizadas  
- Cada conta possui:
  - Saldo atual  
  - Histórico de transações que movimentaram essa conta  
  - Vinculação a um orçamento
- Regras principais:
  - Toda transação deve indicar **pelo menos uma conta** (origem ou destino).  
  - Transferências movem saldo entre contas (mesmo orçamento).  
  - A soma dos saldos das contas representa o **patrimônio financeiro monitorado** pelo sistema.
  - Permite reconciliação manual quando há divergências com extratos bancários.

---

## 🔗 Relações entre Conceitos

- **Orçamento** agrupa **categorias, envelopes e transações**.  
- **Categoria** organiza transações e é usada para análise de gastos.  
- **Envelope** define o limite de gasto para uma categoria dentro de um orçamento/período.  
- **Transação** liga:
  - Orçamento ↔ Categoria ↔ Conta ↔ Data ↔ Valor  
- **Conta** registra o efeito real no saldo do usuário.  

---

## 🧠 Metadados Estruturados para IA/RAG

```yaml
document_type: "business_concepts"
domain: "personal_finance"
audience: ["developers", "product_managers", "business_analysts"]
complexity: "intermediate"
tags:
  - "core_concepts"
  - "budgets"
  - "transactions"
  - "accounts"
  - "envelopes"
ai_context: "Central domain concepts for the simplified financial control system, limited to budgets, categories, envelopes, transactions and accounts"
related_docs:
  - "product-vision/overview.md"
  - "product-vision/use-cases.md"
  - "../technical/backend-architecture/domain-model.md"
last_updated: "2025-11-26"
```


