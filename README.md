# 📊 Telecom X — Análise de Evasão de Clientes (Churn)

## 📌 Propósito do Projeto
Este projeto tem como objetivo analisar a evasão de clientes (churn) da empresa fictícia **Telecom X** por meio de técnicas de **ETL (Extração, Transformação e Carga)** e **Análise Exploratória de Dados (EDA)** utilizando Python.

A proposta é entender padrões de cancelamento, identificar fatores associados ao churn e preparar os dados para futuras análises preditivas pela equipe de Data Science.

---

## 🎯 Objetivos da Análise
- Realizar a extração de dados em formato JSON provenientes de uma API
- Limpar, tratar e transformar os dados
- Realizar análises exploratórias e gerar visualizações
- Identificar padrões associados à evasão de clientes
- Produzir insights que possam auxiliar estratégias de retenção

---

## 🗂️ Estrutura do Projeto

TelecomX-Churn-Analysis/
│
├── TelecomX_Data.json # Base de dados original
├── TelecomX_Analise.ipynb # Notebook principal com ETL e EDA
├── README.md # Documentação do projeto
└── images/ # (Opcional) gráficos exportados

---

## ⚙️ Tecnologias Utilizadas
- Python
- Pandas
- Matplotlib
- Google Colab / Jupyter Notebook

---

## 🔄 Processo de ETL

### 🔹 Extração
- Dados carregados em formato JSON
- Normalização de dados aninhados

### 🔹 Transformação
- Padronização dos nomes das colunas
- Conversão de tipos de dados
- Tratamento de valores inconsistentes
- Conversão da variável Churn em formato numérico

### 🔹 Carga
- Consolidação dos dados em um único DataFrame estruturado
- Preparação para análise exploratória

---

## 📊 Exemplos de Análises e Gráficos

### 📈 Distribuição Geral do Churn
- Visualização da proporção de clientes ativos vs cancelados

### 📉 Evasão por Tipo de Contrato
- Contratos mensais apresentaram maior taxa de cancelamento

### ⏳ Tempo de Permanência vs Churn
- Clientes com menor tempo de empresa apresentaram maior evasão

### 💰 Valor Mensal vs Churn
- Clientes com cobranças mensais mais altas demonstraram maior tendência ao cancelamento

### 💳 Método de Pagamento vs Churn
- Diferenças comportamentais associadas ao tipo de pagamento utilizado

---

## 🧠 Principais Insights
- Aproximadamente 25% dos clientes cancelaram os serviços
- Contratos mensais possuem maior risco de churn
- Primeiros meses do cliente representam período crítico
- Valores mensais elevados podem influenciar cancelamentos
- Métodos de pagamento recorrentes contribuem para retenção

---

## ▶️ Como Executar o Projeto

### 🔹 Opção 1 — Google Colab
1. Acesse o Google Colab
2. Faça upload do notebook `.ipynb`
3. Faça upload do arquivo `TelecomX_Data.json`
4. Execute as células em ordem
