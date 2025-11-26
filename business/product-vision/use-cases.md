---
title: "Use Cases - Núcleo Financeiro"
version: "0.1.0"
status: "draft"
last_updated: "2025-11-26"
document_type: "business_use_cases"
domain: "personal_finance"
tags:
  - "use_cases"
  - "budgets"
  - "transactions"
  - "accounts"
---

# Use Cases - Casos de Uso Prioritários do Núcleo Financeiro

---

## 👤 Gestão Individual de Orçamentos

- Criar um orçamento pessoal (ex: "Pessoal", "Casa", "Negócios").  
- Definir categorias relevantes para aquele contexto.  
- Definir envelopes (limites) por categoria para o mês.  
- Registrar receitas e despesas do dia a dia.  
- Acompanhar se está dentro ou fora dos limites definidos.  

### Fluxo Típico
1. Usuário cria o orçamento "Casa".  
2. Adiciona categorias: "Mercado", "Aluguel", "Contas Fixas", "Transporte".  
3. Define envelopes para cada categoria (ex: Mercado = R$ 1.500).  
4. Ao longo do mês, lança transações de mercado, contas e transporte.  
5. Acompanha se algum envelope está estourando.  

---

## 🔁 Planejamento Contínuo com Transações Futuras

- Lançar contas fixas e receitas recorrentes com data futura.  
- Registrar despesas planejadas (ex: viagem, aniversário, manutenção do carro).  
- Visualizar projeção de gastos e saldo por orçamento.  

### Rotina Semanal de Planejamento
1. Revisar transações da semana por categoria.  
2. Lançar transações futuras (salário, contas do mês, despesas planejadas).  
3. Ajustar envelopes se algum limite estiver muito acima/abaixo da realidade.  
4. Verificar se haverá folga ou aperto no orçamento nas próximas semanas.  

---

## 📅 Transações Passadas, Presentes e Futuras

### Transações Futuras
- Agendar:
  - Salário do próximo mês  
  - Contas de luz, água, internet  
  - Parcela de um serviço (ex: academia)  
  - Despesas planejadas (ex: consulta médica)  

### Transações Passadas
- Registrar compras esquecidas com a data correta.  
- Corrigir lançamentos feitos com valor/categoria errados.  
- Conciliação com extrato bancário (ajustar o sistema à realidade).  

### Transações Presentes
- Lançamento do dia a dia (ex: mercado, transporte, refeição).  
- Marcar transação como realizada no momento do gasto/receita.  

---

## 🏦 Controle de Contas

- Cadastrar contas:
  - Conta Corrente  
  - Conta Poupança  
  - Carteira física  
  - Carteira digital  
- Visualizar o saldo de cada conta.  
- Registrar transferências entre contas (ex: saque, transferência bancária).  
- Garantir que a soma das contas reflita o patrimônio monitorado.  

### Cenários Típicos
- Receber salário em uma conta e transferir parte para poupança.  
- Sacar dinheiro da conta corrente para carteira física.  
- Enviar dinheiro de uma carteira digital para a conta bancária.  

---

## 📊 Acompanhamento de Orçamento e Envelopes

- Ver quanto já foi gasto em cada envelope do orçamento.  
- Ver quanto ainda falta gastar em cada categoria.  
- Identificar rapidamente:
  - Categorias estouradas  
  - Categorias com folga  
- Avaliar, ao final de um período (mês):
  - Onde se gastou mais do que o planejado  
  - Onde foi possível economizar  

---

## 🎯 Jornadas Críticas do Usuário

### Jornada 1: Primeiro Orçamento (Novo Usuário)
1. Usuário decide "organizar as finanças da casa".  
2. Cria orçamento "Casa".  
3. Usa um preset de categorias sugeridas.  
4. Define valores de envelope para cada categoria.  
5. Lança as primeiras transações (mercado, transporte, contas).  

### Jornada 2: Planejamento com Transações Futuras
1. Usuário quer "não ser pego de surpresa" com contas.  
2. Lança contas fixas (água, luz, internet) do mês inteiro.  
3. Lança salário como transação futura.  
4. Visualiza se o orçamento suporta todas as contas e gastos previstos.  

### Jornada 3: Controle de Contas
1. Usuário cadastra "Conta Corrente" e "Poupança".  
2. Registra o saldo inicial de cada conta.  
3. Ao receber o salário, lança receita na conta corrente.  
4. Transfere parte do dinheiro para a poupança.  
5. Acompanha os saldos de cada conta ao longo do tempo.  

---

## 🧠 Metadados Estruturados para IA/RAG

```yaml
document_type: "business_use_cases"
domain: "personal_finance"
audience: ["product_managers", "developers", "qa_engineers"]
complexity: "intermediate"
tags:
  - "use_cases"
  - "budgets"
  - "transactions"
  - "accounts"
  - "envelopes"
ai_context: "Core user journeys and scenarios for the simplified financial control system without cards or sharing"
related_docs:
  - "../core-concepts.md"
  - "./overview.md"
  - "../03_funcionalidades_core.md"
last_updated: "2025-11-26"
```


