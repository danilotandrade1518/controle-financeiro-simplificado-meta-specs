---
title: "Overview - Controle Financeiro Simplificado"
version: "0.1.0"
status: "draft"
last_updated: "2025-11-26"
document_type: "business_overview"
domain: "personal_finance"
tags:
  - "overview"
  - "product_vision"
  - "core_financial_management"
---

# Overview - Visão Geral do Produto

---

## 🎯 Propósito da Ferramenta

O **Controle Financeiro Simplificado** é uma plataforma de gestão financeira pessoal voltada para pessoas físicas que desejam **organizar o dia a dia financeiro** de forma clara e prática, com foco em:

- Entender **para onde o dinheiro está indo**  
- Planejar e acompanhar **limites de gastos por categoria**  
- Controlar **transações passadas, presentes e futuras**  
- Saber **onde o dinheiro está fisicamente** (contas)  

> Esta versão é propositalmente **enxuta**: não há cartões de crédito, faturas, compartilhamento familiar ou gamificação. O foco é construir um **núcleo financeiro sólido e didático**.

---

## 🧱 Princípios do Produto

- **Simplicidade por padrão:** telas e conceitos fáceis de entender para quem não é especialista em finanças.  
- **Núcleo financeiro completo:** orçamentos, categorias, envelopes, transações e contas funcionando de ponta a ponta.  
- **Controle visual:** o usuário enxerga rapidamente limites, gastos e saldos.  
- **Planejamento temporal:** transações passadas, presentes e futuras em um único fluxo.  
- **Base para evolução:** a arquitetura e os conceitos são pensados para crescer no futuro (cartões, metas, compartilhamento etc.).

---

## 📊 Visão Funcional de Alto Nível

- **Orçamentos:** espaços virtuais que agrupam categorias, envelopes e transações por contexto (ex: “Casa”, “Pessoal”, “Negócios”).  
- **Categorias:** tipos de receita e despesa (alimentação, moradia, transporte…) baseados em um modelo simples (inspirado em 50-30-20).  
- **Envelopes:** limites de gastos por categoria dentro de um orçamento mensal.  
- **Transações:** registros de entradas e saídas de dinheiro, com suporte a datas passadas, atuais e futuras.  
- **Contas:** representação de onde o dinheiro está fisicamente (conta corrente, poupança, carteira, etc.).  

---

## 🔐 Visão de Confiança (versão simplificada)

- **Segurança básica:** autenticação, proteção de dados em trânsito e em repouso (nível conceitual).  
- **Privacidade:** foco em coletar apenas o necessário para funcionamento do sistema.  
- **Isolamento de dados:** cada usuário vê apenas seus próprios orçamentos, categorias, envelopes, transações e contas.  

---

## ✅ Resumo

O **Controle Financeiro Simplificado** entrega um conjunto enxuto de funcionalidades que atendem o essencial:

- Criar e gerenciar orçamentos  
- Definir categorias e limites (envelopes)  
- Registrar e planejar transações ao longo do tempo  
- Acompanhar saldos por conta  

Ele serve como **base estruturada**, otimizada para IA/RAG, sobre a qual versões futuras podem adicionar metas, cartões, compartilhamento e outros módulos avançados.

---

## 🧠 Metadados Estruturados para IA/RAG

```yaml
document_type: "business_overview"
domain: "personal_finance"
audience: ["product_managers", "developers", "business_analysts"]
complexity: "basic"
tags:
  - "overview"
  - "product_vision"
  - "core_financial_management"
ai_context: "High-level product overview for the simplified financial control system focusing only on budgets, categories, envelopes, transactions and accounts"
related_docs:
  - "../index.md"
  - "../core-concepts.md"
  - "./use-cases.md"
last_updated: "2025-11-26"
```


