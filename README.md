# 🚀 Detecção de Anomalias em Transações Usando Python

![Python](https://img.shields.io/badge/python-3.14-blue?logo=python)
![Google Colab](https://img.shields.io/badge/Google_Colab-available-yellow?logo=googlecolab)
![Build](https://img.shields.io/badge/build-success-success)
![Status](https://img.shields.io/badge/status-concluído-brightgreen)
![GitHub last commit](https://img.shields.io/github/last-commit/cristianorr38/Deteccao-Anomalias-Transacoes-Python)

![GitHub Stars](https://img.shields.io/github/stars/cristianorr38/Deteccao-Anomalias-Transacoes-Python)
![GitHub forks](https://img.shields.io/github/forks/cristianorr38/Deteccao-Anomalias-Transacoes-Python?style=social)
![Versão](https://img.shields.io/badge/release-v1.0.0-lightgray)
![Licença](https://img.shields.io/badge/licença-MIT-lightgray)

---

## 📌 Objetivo do Projeto
Desenvolver um modelo robusto de **machine learning** capaz de identificar transações fraudulentas em cartões de crédito, minimizando falsos negativos e maximizando a segurança.

---

## 🛠️ Metodologia

1. **Carregamento de Dados**: Dataset `creditcard.csv` com features anonimizadas e rótulo `Class`.
2. **Análise Exploratória (EDA)**: Identificação do desbalanceamento extremo entre classes.
3. **Engenharia de Features**:
   - Transformação logarítmica em `Amount` → `Amount_log`.
   - Escalonamento com `StandardScaler` → `Amount_scaled`.
4. **Divisão de Dados**: Treino e teste estratificados por `Class`.
5. **Otimização de Hiperparâmetros**:
   - Modelo: `XGBoostClassifier`.
   - Busca: `RandomizedSearchCV` com métrica `recall`.
6. **Balanceamento de Dados**:
   - Aplicação de **SMOTE** para criar exemplos sintéticos da classe minoritária.
7. **Treinamento e Avaliação Final**:
   - Treino com dados balanceados + hiperparâmetros otimizados.
   - Avaliação com **Recall**, **Precisão**, **F1-Score** e **Matriz de Confusão**.

---

## 📊 Resultados

- **Recall (fraude): 1.00**
- **Precisão (fraude): 1.00**
- **F1-Score (fraude): 1.00**

**Relatório de Classificação: Modelo XGBoost Original (Dados Desbalanceados)**

<img width="580" height="206" alt="image" src="https://github.com/user-attachments/assets/486a6a88-46ae-4c07-a8fa-d0e58253f4f4" />

**Matriz de Confusão: Modelo XGBoost Original (Dados Desbalanceados)**

<img width="580" height="306" alt="image" src="https://github.com/user-attachments/assets/475b9653-d120-496d-8d4a-cde8de76a8c0" />

**Relatório de Classificação: Modelo XGBoost com SMOTE (Dados Balanceados)**

<img width="580" height="206" alt="image" src="https://github.com/user-attachments/assets/30ab4865-acbe-47ff-9b19-31e0daeb8b57" />

**Matriz de Confusão: Modelo XGBoost com SMOTE (Dados Balanceados)**

<img width="580" height="306" alt="image" src="https://github.com/user-attachments/assets/02cb4faa-9230-470b-aea5-d47ba0d5d34f" />

> O modelo identificou **100% das transações fraudulentas** no conjunto de teste balanceado por SMOTE.  
> ⚠️ Interpretação cautelosa: resultados perfeitos em dados sintéticos podem ser otimistas frente a dados reais desbalanceados.

---

## 📈 Progresso do Projeto

- [x] Carregamento e análise de dados  
- [x] Engenharia de features  
- [x] Divisão de dados  
- [x] Otimização de hiperparâmetros  
- [x] Balanceamento com SMOTE  
- [x] Treinamento e avaliação final

Progresso atual:  
`███████████████████████` **100% Concluído**

---

## 🗺️ Roadmap

- [x] Implementação inicial com XGBoost  
- [x] Aplicação de SMOTE para balanceamento  
- [x] Otimização de hiperparâmetros com RandomizedSearchCV  
- [x] Avaliação com métricas de classificação  

---

## 📂 Estrutura do Projeto
```plaintext
📂 Deteccao-Anomalias-Transacoes-Python
├── 📂 data
│   └── 📄 base_dados.txt (creditcard.csv)
├── 📂 docs
│   └── 📄 Relatorio_final_projeto.pdf
├── 📂 scripts
│   └── 📄 script.py
├── 📄 LICENSE
└── 📄 README.md
```

---

## ▶️ Como Executar

1. **Salvar o script** como `script.py`.
2. **Instalar dependências**:
   ```bash
   pip install pandas numpy scikit-learn xgboost imbalanced-learn matplotlib seaborn scipy
   ```
3. **Executar o script:**
   ```bash
   python script.py
   ```
O script irá carregar os dados, realizar engenharia de features, otimizar hiperparâmetros, aplicar SMOTE, treinar o modelo final e imprimir relatório de classificação + matriz de confusão.
   
---

## 📦 Release Notes - v1.0.0

### 🎯 Título

Versão Final - Deteccao-Anomalias-Transacoes-Python

### 👨‍💻 Autor

Cristiano Rodrigues Rosa

### 📝 Descrição

Esta é a primeira versão oficial do projeto **Desafio DIO - Detecção de Anomalias em Transações Financeiras**.  
O projeto foi desenvolvido utilizando **Google Colab**, com documentação completa no **GitHub**.

---

## 📜 Licença

Este projeto está licenciado sob a **MIT License**.  
Sinta-se livre para usar, modificar e compartilhar, mantendo os créditos ao autor.
