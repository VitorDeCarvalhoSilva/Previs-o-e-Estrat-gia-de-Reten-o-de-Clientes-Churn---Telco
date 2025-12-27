# 📊 Previsão e Estratégia de Retenção de Clientes (Churn) - Telco

![Data Science](https://img.shields.io/badge/Data%20Science-Churn%20Prediction-blue)
![Python](https://img.shields.io/badge/Python-3.8+-green)
![Machine Learning](https://img.shields.io/badge/ML-Random%20Forest-orange)

## 📌 Visão Geral do Projeto

Este projeto utiliza **Machine Learning** e **Análise Prescritiva** para resolver um dos maiores desafios do setor de telecomunicações: o **Churn (Cancelamento de Clientes)**. Através da análise de dados históricos da IBM Telco, o modelo identifica clientes em risco e simula o impacto financeiro de ações corretivas.

### 🎯 Objetivo

Desenvolver um modelo preditivo robusto para identificar a probabilidade de evasão e criar um cenário de otimização focado nos 5 principais fatores de influência, visando a máxima retenção de receita.

---

## 🏗️ Estrutura do Projeto

O desenvolvimento foi estruturado para garantir clareza técnica e foco em resultados de negócio:

1.  **Exploração e Limpeza de Dados (EDA):** Identificação de padrões comportamentais e tratamento de dados financeiros (conversão da coluna `TotalCharges`).
2.  **Engenharia de Variáveis:** Aplicação de _One-Hot Encoding_ para transformar variáveis categóricas em formatos processáveis pelo modelo.
3.  **Modelagem Preditiva:** Treinamento do algoritmo **Random Forest Classifier** para classificação de risco.
4.  **Segmentação de Risco:** Divisão da base de clientes em faixas: **Baixo, Médio, Alto e Crítico**.
5.  **Análise de ROI e Impacto Financeiro:** Simulação de redução de perdas através da alteração de variáveis estratégicas.

---

## 📈 Principais Insights de Negócio

A análise revelou que o Churn não é aleatório, mas sim impulsionado por fatores específicos:

- **Tipo de Contrato:** Clientes com contratos mensais (_Month-to-month_) possuem o maior índice de evasão.
- **Falta de Serviços Adicionais:** A ausência de suporte técnico e segurança online aumenta drasticamente a probabilidade de cancelamento.
- **Tempo de Casa (Tenure):** Os primeiros 12 meses são cruciais; após esse período, a taxa de churn cai significativamente.

---

## 🤖 O Modelo de Machine Learning

O modelo **Random Forest** foi escolhido por sua excelente capacidade de lidar com dados não lineares e fornecer a importância de cada variável (_Feature Importance_).

### Diferencial Técnico: Segmentação por Risco

Em vez de uma predição binária (Sim/Não), o modelo gera uma **probabilidade de Churn**, permitindo ações personalizadas:

- **Risco Crítico (> 80%):** Ação imediata (contato direto).
- **Risco Alto (50-80%):** Ofertas de fidelização e descontos.
- **Risco Médio/Baixo:** Campanhas de engajamento e monitoramento.

---

## 💰 Caso de Negócio: ROI e Perdas Evitadas

Este projeto foca na **Análise Prescritiva**, simulando o que aconteceria se a empresa otimizasse os principais pontos de atrito.

### 🔴 O Custo da Inércia

Identificamos que o faturamento anual em risco (clientes com alta chance de saída) representa uma perda potencial de **R$ [Insira seu valor aqui]**.

### 🟢 Cenário Otimizado

Ao simular a conversão de contratos mensais para anuais e a inclusão de suporte técnico para clientes em risco:

- **Recuperação de Receita:** O modelo projeta uma redução de churn de aproximadamente **[Insira sua %]%**.
- **Valor Salvo:** Estimativa de **R$ [Insira o valor recuperado]** mantidos no faturamento anual da empresa.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Python
- **Bibliotecas de Dados:** Pandas, NumPy
- **Visualização:** Seaborn, Matplotlib
- **Machine Learning:** Scikit-Learn

---

## 🚀 Como Executar o Projeto

1. Clone este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/projeto-churn-telco.git](https://github.com/seu-usuario/projeto-churn-telco.git)
   ```
2. Instale as dependências:

```bash
pip install pandas scikit-learn seaborn matplotlib
```

3. Execute o arquivo main.ipynb no JupyterNotebook ou VSCode
