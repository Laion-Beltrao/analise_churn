# Análise de Churn — Telco Customer Churn

> Estudo de caso de Machine Learning para previsão de cancelamento de clientes em uma empresa de telecomunicações.

---

## Sobre o Projeto

Este projeto tem como objetivo analisar e prever o **churn** (cancelamento) de clientes de uma empresa de telecomunicações, utilizando técnicas de análise exploratória de dados (EDA) e modelos de Machine Learning.

A capacidade de identificar clientes com alta probabilidade de cancelamento permite que a empresa tome **ações proativas de retenção**, reduzindo custos e aumentando a receita recorrente.

---

## Dataset

- **Fonte:** [Kaggle — Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn/data)
- **Volume:** ~7.000 registros de clientes
- **Variável alvo:** `Churn` (1 = cancelou, 0 = não cancelou)

### Principais features

| Feature | Descrição |
|---|---|
| `tenure` | Meses de permanência do cliente |
| `MonthlyCharges` | Valor cobrado mensalmente |
| `TotalCharges` | Valor total cobrado |
| `Contract` | Tipo de contrato (mensal, 1 ano, 2 anos) |
| `InternetService` | Tipo de serviço de internet |
| `PaymentMethod` | Método de pagamento |

---

## Metodologia

```
1. Data Collection & Understanding
2. Data Cleaning & Preprocessing
3. Feature Engineering
4. Análise Exploratória (EDA)
5. Modelagem com Machine Learning
6. Avaliação e Seleção do Melhor Modelo
```

### Feature Engineering

Foram criadas duas novas variáveis para enriquecer o modelo:

- **`AvgMonthlySpend`** — gasto médio mensal por mês de permanência
- **`CustomerType`** — classifica clientes como `Loyal` (tenure > 24 meses) ou `New`

---

## 📊 Principais Insights da EDA

- **Contratos mensais** concentram a maior taxa de churn — clientes sem vínculo de longo prazo cancelam com muito mais frequência.
- **Clientes que cancelaram pagavam mais**: mediana de ~R$80/mês contra ~R$62/mês dos que permaneceram.
- **Clientes de longa data são mais fiéis** — quanto maior o `tenure`, menor a probabilidade de churn.
- O dataset apresenta **desequilíbrio de classes** (~26% churn vs ~74% não churn), o que exige atenção na avaliação dos modelos.

---

## Modelos Testados

| Modelo | Observação |
|---|---|
| Logistic Regression | ✅ Melhor desempenho geral |
| Gradient Boosting | 2º melhor desempenho |
| Random Forest | Bom desempenho, mas abaixo dos anteriores |
| Decision Tree | Menor desempenho (overfitting) |

### Modelo Selecionado: Logistic Regression

O modelo final foi treinado com `class_weight='balanced'` para lidar com o desbalanceamento das classes, priorizando a identificação correta dos casos de churn.

**Métricas avaliadas:** Accuracy, Precision, Recall, F1-Score e ROC-AUC

> ⚠️ **Principal desafio:** Minimizar os **Falsos Negativos** (FN) — clientes que vão cancelar mas o modelo não consegue identificar — pois representam oportunidades de retenção perdidas.

---

## 🛠️ Tecnologias Utilizadas

- **Python 3.x**
- **Pandas & NumPy** — manipulação e análise de dados
- **Matplotlib & Seaborn** — visualizações
- **Scikit-learn** — pré-processamento, modelagem e avaliação

---

## Conclusão

O estudo demonstrou que é possível prever com boa eficácia o churn de clientes de telecomunicações. O modelo de **Regressão Logística com balanceamento de classes** apresentou o melhor equilíbrio entre precisão e recall, sendo o mais adequado para o objetivo de negócio.

Os principais fatores associados ao churn foram: tipo de contrato (mensal), valor da mensalidade elevado e baixo tempo de permanência. Esses achados podem subsidiar estratégias de retenção direcionadas e ações de fidelização.

---

## Autor

Laion Beltrão Araújo
`LinkedIn`- https://www.linkedin.com/in/laionbeltrao/