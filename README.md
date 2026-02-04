# 🌲 Classificação de Risco de Crédito com Random Forest

Este projeto utiliza o algoritmo **Random Forest** para classificar perfis de crédito como "bom" ou "ruim". O objetivo é comparar o desempenho de um modelo de conjunto (*ensemble*) com uma base de regressão logística e identificar quais variáveis são mais críticas para a análise de risco.

## 📊 O Dataset

Foi utilizado o **Statlog (German Credit Data)**, obtido via biblioteca `ucimlrepo`.

* **Instâncias**: 1000.
* **Atributos**: 20 (incluindo idade, histórico de crédito, valor do empréstimo e ocupação).
* **Objetivo**: Classificar o alvo `class` (1 = Bom, 2 = Ruim).

## 🛠️ Pipeline de Desenvolvimento

O código presente no notebook `randomforestclassifier.py` executa as seguintes etapas:

1. **Pré-processamento**: Conversão de variáveis categóricas via *One-Hot Encoding* e normalização dos dados com *StandardScaler*.
2. **Treinamento**: Implementação dos modelos **Logistic Regression** e **Random Forest Classifier**.
3. **Avaliação**: Uso de métricas como Acurácia, *Precision*, *Recall* e Matriz de Confusão para medir a performance.
4. **Importância das Features**: Extração das variáveis que mais impactam na decisão do modelo.

## 🚀 Como Executar

1. Clone o repositório:
```bash
git clone https://github.com/seu-usuario/nome-do-repositorio.git

```

2. Instale as dependências necessárias:
```bash
pip install pandas scikit-learn seaborn matplotlib ucimlrepo

```

3. Abra o arquivo `randomforestclassifier.py` em seu ambiente Jupyter ou Google Colab e execute as células.

## 💻 Tecnologias

* **Python**
* **Scikit-learn**
* **Pandas**
* **Seaborn/Matplotlib**

---
