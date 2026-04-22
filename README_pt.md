# 🤖 Previsão de Diabetes com PySpark MLlib

## 🌐 Visão Geral

Este projeto constrói um pipeline de **machine learning utilizando PySpark MLlib** para prever a probabilidade de diabetes com base em dados clínicos.

O objetivo é apoiar decisões médicas, identificando pacientes com maior risco.

---

## 🛠️ Tecnologias

- PySpark (MLlib)
- Spark SQL
- Python
- Machine Learning

---

## 📥 Fonte dos Dados

- Base de dados clínica com registros de pacientes  
- Variáveis demográficas, fisiológicas e laboratoriais  
- Variável alvo: `diabetes_mellitus`  

---

## 🔄 Pipeline de Dados

### 1. Limpeza de Dados
- Remoção de colunas com mais de 50% de valores nulos  
- Remoção de colunas de identificação  

### 2. Tratamento de Nulos
- Numéricas → mediana  
- Inteiras → moda  
- Categóricas → "Uninformed"  

### 3. Encoding
- Conversão de variáveis categóricas em índices  

### 4. Normalização
- Escalonamento das variáveis numéricas pelo valor máximo  

### 5. Balanceamento
- Upsampling via pesos de amostra  

---

## 🔀 Divisão dos Dados

- 75% treino  
- 25% validação  
- Base externa utilizada para teste  

---

## 🤖 Modelos

Foram treinados dois modelos:

### Regressão Logística
- Modelo interpretável  
- Útil para análise de fatores de risco  

### Random Forest
- Captura relações não lineares  
- Melhor performance preditiva  

---

## 📊 Métricas

- AUC  
- Accuracy  
- Precision  
- Recall  
- F1-score  

---

## 📈 Resultados

- Ambos os modelos apresentaram bom desempenho (AUC ≈ 0.82)  
- Recall alto (~0.7) para pacientes com diabetes  
- Precision menor (~0.45–0.48), indicando falsos positivos  
- Random Forest apresenta melhor capacidade de generalização  

---

## 🧠 Insights

- Prioridade em recall é adequada para contexto médico  
- Trade-off entre interpretabilidade e performance  
- Desbalanceamento impacta significativamente o modelo  

---

## 🔧 Melhorias Sugeridas

- Seleção de features  
- Ajuste de hiperparâmetros  
- Técnicas avançadas de balanceamento (ex: SMOTE)  
- Engenharia de variáveis  
- Redução de dimensionalidade  

---

## 🧠 Aprendizados

- Construção de pipelines com PySpark  
- Processamento de grandes volumes de dados  
- Importância do pré-processamento  
- Avaliação de modelos em cenários reais  

---

## 🔮 Conclusão

Este projeto demonstra um pipeline completo de machine learning com PySpark, destacando desafios como desbalanceamento de classes e a importância da escolha do modelo.