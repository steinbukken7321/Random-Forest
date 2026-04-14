# 🤖 Classificação e Comparação de Modelos

Este repositório reúne implementações de Aprendizagem Supervisionada aplicadas a dois cenários distintos. O diferencial deste projeto é a aplicação do algoritmo Random Forest para a análise de risco financeiro, comparando-o com outros modelos de classificação no domínio da saúde.

## 📊 Estrutura dos Experimentos

### 1. Risco de Crédito (Foco em Random Forest)
Nesta seção, o objetivo foi prever o risco de crédito (Bom/Ruim) utilizando o dataset **Statlog (German Credit Data)**. 
* **Modelo Principal:** Random Forest Classifier.
* **Objetivo:** Identificar se um modelo de conjunto (*ensemble*) supera a base de regressão logística na detecção de inadimplência e quais variáveis socioeconômicas são mais críticas para o risco.

### 2. Diagnóstico de Saúde (Comparativo de Modelos)
Utilizando o dataset **Breast Cancer Wisconsin**, foi realizada uma comparação entre diferentes arquiteturas para classificação binária (Maligno/Benigno):
* **Decision Tree:** Para visualização de regras de decisão simples.
* **SVM (Support Vector Machines):** Para encontrar a melhor margem de separação entre as classes.
* **Random Forest:** Aplicado aqui também para validar sua performance em dados médicos.

## 🧠 Modelos Implementados
* **Decision Tree:** Regras de decisão intuitivas aplicadas ao dataset de saúde.
* **Random Forest:** **O modelo central do teste de crédito**, também validado no dataset de saúde.
* **SVM:** Focado na separação complexa de dados no dataset de saúde.
* **Logistic Regression:** Utilizado como *baseline* (ponto de partida) no modelo de crédito.

## 🛠️ Arquivos no Repositório
* `randomforestclassifier.py`: Script focado exclusivamente na **análise de risco de crédito** com Random Forest.
* `DecisionTreee_Random_Forest_SVM.ipynb`: Notebook comparativo explorando múltiplos algoritmos no contexto de diagnóstico médico.

## 📈 Pipeline de Desenvolvimento
1.  **Pré-processamento:** Conversão de variáveis categóricas via *One-Hot Encoding* e normalização com *StandardScaler*.
2.  **Treinamento:** Divisão rigorosa em conjuntos de treino e teste.
3.  **Avaliação:** Uso de métricas como Acurácia, *Precision*, *Recall* e Matriz de Confusão.
4.  **Importância das Features:** Extração das variáveis que mais impactam na decisão (especialmente no modelo de crédito).

## 🚀 Como Executar
1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/ml-classification-models.git
```
2. Instale as dependências:
```bash
pip install pandas scikit-learn seaborn matplotlib ucimlrepo
```

## 💻 Tecnologias
* **Python**
* **Scikit-learn**
* **Pandas**
* **Seaborn & Matplotlib**
