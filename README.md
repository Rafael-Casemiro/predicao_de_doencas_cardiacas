# Predição de Doenças Cardíacas com XGBoost

Este projeto consiste em um modelo de Machine Learning desenvolvido para prever a presença de doenças cardíacas em pacientes com base em atributos clínicos. O modelo utiliza o algoritmo **XGBoost** e foi treinado com o famoso dataset **Cleveland Heart Disease** do repositório da UCI.

## 📋 Sobre o Projeto

O objetivo principal é classificar pacientes em dois grupos:
* **0:** Saudável (ausência de doença cardíaca).
* **1:** Doente (presença de doença cardíaca).

O projeto cobre todo o pipeline de ciência de dados, desde a coleta e limpeza dos dados até o treinamento e avaliação do modelo.

## 📊 Dataset

Foi utilizado o **Processed Cleveland Heart Disease Dataset** do UCI Machine Learning Repository.

* **Fonte:** [UCI Heart Disease Data](https://archive.ics.uci.edu/ml/machine-learning-databases/heart-disease/processed.cleveland.data)
* **Tamanho original:** 303 observações (reduzido para 297 após remoção de valores nulos).
* **Atributos (Features):**
    * `age`: Idade
    * `sex`: Sexo
    * `cp`: Tipo de dor no peito (categórica)
    * `trestbps`: Pressão arterial em repouso
    * `chol`: Colesterol sérico
    * `fbs`: Açúcar no sangue em jejum
    * `restecg`: Resultados eletrocardiográficos em repouso (categórica)
    * `thalach`: Frequência cardíaca máxima
    * `exang`: Angina induzida por exercício
    * `oldpeak`: Depressão de ST induzida por exercício
    * `slope`: Inclinação do segmento ST (categórica)
    * `ca`: Número de vasos principais coloridos por fluoroscopia
    * `thal`: Talassemia (categórica)
* **Target:** Variável alvo convertida para binário (0 = ausência, 1 = presença).

## 🛠 Tecnologias Utilizadas

O projeto foi desenvolvido em **Python** utilizando as seguintes bibliotecas:

* **Pandas:** Manipulação e limpeza de dados.
* **NumPy:** Operações numéricas.
* **Matplotlib & Seaborn:** Visualização de dados (Matriz de Confusão e Feature Importance).
* **Scikit-Learn:** Divisão de dados (train/test split) e métricas de avaliação.
* **XGBoost:** Algoritmo de classificação (Gradient Boosting).

## 🚀 Etapas do Projeto

O notebook segue a seguinte estrutura:

1.  **Carregamento dos Dados:** Importação direta da URL da UCI, tratando valores nulos (`?`).
2.  **Limpeza de Dados:** Remoção de linhas com dados faltantes (`dropna`).
3.  **Pré-processamento:**
    * Tratamento de variáveis categóricas (`cp`, `restecg`, `slope`, `thal`) utilizando **One-Hot Encoding** (`get_dummies`).
    * Binarização da variável `target` (transformando valores 1-4 em 1).
4.  **Divisão dos Dados:** Separação em treino e teste (80/20) com estratificação para manter o balanceamento das classes.
5.  **Treinamento:** Criação e ajuste do modelo `XGBClassifier` com métrica `logloss`.
6.  **Avaliação:**
    * Cálculo da **Acurácia** (aprox. 87% nos testes).
    * Geração do **Relatório de Classificação** (Precision, Recall, F1-Score).
    * Visualização da **Matriz de Confusão**.
    * Análise de **Importância das Features** (quais exames pesaram mais na decisão do modelo).

## 📈 Resultados

O modelo atingiu uma acurácia satisfatória nos dados de teste, demonstrando boa capacidade de generalização.

* **Acurácia:** ~0.87
* **Principais Preditores:** O gráfico de importância das features destaca variáveis como tipo de dor no peito (`cp`), talassemia (`thal`) e número de vasos (`ca`) como fatores determinantes.

## ✒️ Autor

* **Rafael Casemiro** - *Desenvolvimento do Projeto*

---
*Este projeto foi desenvolvido como parte de atividades práticas de Machine Learning.*
