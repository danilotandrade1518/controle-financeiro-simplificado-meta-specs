---
title: "Funcionalidades Core - Núcleo Financeiro"
version: "0.1.0"
status: "draft"
last_updated: "2025-11-26"
document_type: "business_features"
domain: "personal_finance"
tags:
  - "core_features"
  - "financial_core"
  - "budgets"
  - "transactions"
---

# 🎯 Funcionalidades Core - Núcleo Financeiro

---

## 🏛 Visão Geral

As **funcionalidades core** desta versão do sistema são os pilares que compõem o **núcleo financeiro**.  
São focadas em entregar o essencial:

- Organizar o dinheiro por **orçamentos**  
- Classificar gastos em **categorias**  
- Planejar limites por **envelopes**  
- Registrar e projetar **transações**  
- Controlar onde o dinheiro está via **contas**  

> Não há, nesta versão, metas SMART, cartões de crédito, faturas, compartilhamento familiar ou gamificação.

---

## 🔢 Lista de Funcionalidades Core

### 1. 💡 Gestão de Orçamentos

**O que é:**  
Módulo que permite criar e gerenciar **orçamentos** por contexto (ex: Casa, Pessoal, Negócios).

**Principais capacidades:**
- Criar múltiplos orçamentos.  
- Editar nome e configurações básicas do orçamento.  
- Ativar/desativar orçamentos (arquivamento lógico).  
- Visualizar resumo de:
  - Gasto total no período  
  - Limites de envelopes  
  - Saldo agregado (derivado das contas/transações)  

---

### 2. 🗂️ Gestão de Categorias

**O que é:**  
Sistema para organizar receitas e despesas em **categorias** significativas para análise.

**Principais capacidades:**
- Usar um conjunto inicial de categorias sugeridas (baseado em Essenciais / Estilo de Vida / Prioridades Financeiras).  
- Criar, editar e remover categorias personalizadas.  
- Associar categorias a orçamentos (comportamento global ou por orçamento, a definir na implementação).  

---

### 3. 💰 Envelopes por Categoria

**O que é:**  
Módulo para definir **limites de gastos (envelopes)** por categoria em um orçamento e período (ex: mês).

**Principais capacidades:**
- Definir valor máximo de gasto por categoria em um orçamento.  
- Visualizar:
  - Valor planejado  
  - Valor gasto  
  - Saldo disponível no envelope  
- Destacar envelopes:
  - Dentro do limite  
  - Próximos de estourar  
  - Estourados  

---

### 4. 💸 Sistema de Transações com Linha do Tempo

**O que é:**  
Módulo para registrar e acompanhar **receitas, despesas e transferências** ao longo do tempo.

**Principais capacidades:**
- Registrar transações com:
  - Tipo (Receita, Despesa, Transferência)  
  - Valor  
  - Data (passada, atual ou futura)  
  - Categoria  
  - Orçamento  
  - Conta(s) envolvidas  
- Status da transação:
  - Realizada  
  - Agendada  
  - Atrasada  
  - Cancelada  
- Visualizar:
  - Lista de transações filtrada por período, categoria, tipo, status  
  - Diferenciação clara entre o que já aconteceu e o que está planejado  

---

### 5. 🏦 Gestão de Contas

**O que é:**  
Módulo para cadastrar e acompanhar **contas** onde o dinheiro está fisicamente.

**Principais capacidades:**
- Cadastrar contas do tipo:
  - Conta Corrente  
  - Conta Poupança  
  - Carteira Física  
  - Carteira Digital  
  - Outros tipos personalizados  
- Registrar saldo inicial das contas.  
- Visualizar saldo atual de cada conta.  
- Registrar **transferências** entre contas.  
- Ver a lista de transações vinculadas a cada conta.  

---

## 🎯 Critérios de Priorização

- **Essencial para uso real:** Sem essas funcionalidades, o usuário não consegue usar o sistema de forma minimamente útil.  
- **Baixa complexidade comparado a versões futuras:** São blocos que podem ser implementados sem dependências em metas, cartões ou colaboração.  
- **Base para crescimento:** Toda funcionalidade futura (metas, cartões, compartilhamento) parte desse núcleo financeiro.  

---

## 🚦 Escopo Deliberadamente Fora do Núcleo

As funcionalidades abaixo **não fazem parte** desta versão simplificada, mas são candidatas naturais para versões futuras:

- Sistema de **metas SMART**.  
- **Cartões de crédito** e **faturas**.  
- **Compartilhamento familiar** e colaboração.  
- **Onboarding orientado a objetivos**.  
- **Relatórios avançados**, gamificação, conteúdo educativo e integrações bancárias.  

---

## 🧠 Metadados Estruturados para IA/RAG

```yaml
document_type: "business_features"
domain: "personal_finance"
audience: ["product_managers", "developers", "architects"]
complexity: "intermediate"
tags:
  - "core_features"
  - "financial_core"
  - "budgets"
  - "transactions"
  - "accounts"
ai_context: "Description of the core features included in the simplified financial control system, explicitly excluding cards, goals and sharing"
related_docs:
  - "core-concepts.md"
  - "product-vision/use-cases.md"
  - "../technical/backend-architecture/overview.md"
last_updated: "2025-11-26"
```


