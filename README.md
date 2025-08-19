# 📊 Análise de Evasão de Clientes (Churn) – TelecomX

Este projeto tem como objetivo analisar a **evasão de clientes (churn)** em uma empresa de telecomunicações, identificando fatores que influenciam a saída de clientes e propondo recomendações práticas para retenção.

---

## 📌 Objetivo
- Entender padrões associados à evasão de clientes.
- Identificar variáveis críticas que impactam o churn.
- Apoiar a tomada de decisão para estratégias de **retenção e fidelização**.

---

## ⚙️ Etapas da Análise

### 1. Extração e Preparação dos Dados
- Importação de dados em formato JSON hospedado em um repositório público.
- Expansão de campos aninhados (cliente, telefone, internet e conta).
- Criação de um **DataFrame consolidado** com todas as variáveis relevantes.

### 2. Limpeza e Transformação
- Padronização de tipos de dados (conversão de booleanos e categóricos).
- Tratamento de valores ausentes e inconsistências.
- Criação de variáveis derivadas, como **`Charges.Daily`** (cobrança diária).

### 3. Análise Exploratória de Dados (EDA)
Foram aplicadas técnicas de exploração com **pandas, matplotlib e seaborn**, incluindo:
- Distribuição percentual de churn.
- Comparação de churn por gênero.
- Análise da relação entre cobrança mensal e evasão.

### 4. Conclusões e Insights
- Clientes com **maior cobrança mensal** apresentam **maior propensão à evasão**.  
- **Contratos mês a mês** e métodos de pagamento menos automáticos concentram mais churn.  
- Há variações no churn por **segmento demográfico** (ex.: gênero).  
- O risco aumenta quando o **valor percebido** do serviço não acompanha o preço.  

### 5. Recomendações
1. Ofertas de retenção segmentadas para perfis de alto risco.  
2. Monitoramento de sinais precoces de churn (atrasos, contatos de suporte).  
3. Incentivar contratos de longo prazo e métodos de pagamento automáticos.  
4. Realizar testes A/B de incentivos de retenção.  
5. Monitorar preços e identif
