# jrbgChallenge_Telecom_X_an-lise_de_evas-o_de_clientes_Parte_2.ipynb
Projeto de análise preditiva de churn em clientes de telecomunicações. Inclui preparação de dados, análise exploratória, tratamento de multicolinearidade e modelagem com regressão logística e Random Forest. Documentado e pronto para reuso.

📊 Telecom X - Parte 2: Análise de Evasão de Clientes
🎯 Propósito do Projeto
Este projeto tem como objetivo prever o churn de clientes (evasão) de uma empresa de telecomunicações, utilizando técnicas de análise de dados e aprendizado de máquina. A partir de variáveis demográficas, contratuais e de uso, buscamos identificar padrões que indiquem a probabilidade de um cliente cancelar o serviço.


📁 Estrutura do Projeto
Telecom-X-Parte2/
│
├── Telecom_X_Parte2.ipynb        # Notebook principal com toda a análise
├── df_limpo.csv                  # Arquivo de dados tratados
├── README.md                     # Documentação do projeto
└── /visualizacoes                # (Opcional) Gráficos gerados durante a EDA



🧹 Preparação dos Dados
- Classificação das variáveis:
- Categóricas: InternetService, Contract, PaymentMethod, etc.
- Numéricas: MonthlyCharges, TotalCharges, tenure, etc.
- Codificação:
- Aplicado get_dummies() com drop_first=True para evitar multicolinearidade.
- A variável alvo Churn foi codificada como Churn_Yes (binária).
- Normalização:
- Utilizado StandardScaler para normalizar os dados antes da regressão logística.
- Separação dos dados:
- Divisão em treino e teste com train_test_split, mantendo a proporção de churn com stratify=y.

🔍 Análise de Multicolinearidade
- Aplicado o Variance Inflation Factor (VIF) para detectar variáveis colineares.
- Remoção de variáveis com VIF elevado ou redundância perfeita.
- Reavaliação após ajustes mostrou VIFs aceitáveis, garantindo estabilidade para modelos lineares.

📈 Modelagem Preditiva
Modelos utilizados:
- Regressão Logística
- Random Forest
Avaliação:
- Métricas como acurácia, ROC AUC, matriz de confusão e relatório de classificação.
- Dados de treino balanceados com SMOTE para lidar com desbalanceamento da variável alvo.

📊 Exemplos de Insights
- Clientes com contratos mensais e serviços de fibra óptica apresentaram maior taxa de churn.
- Variáveis como MonthlyCharges e tenure mostraram forte correlação com a evasão.

⚙️ Instruções para Execução
- Clone o repositório:
git clone https://github.com/seu-usuario/Telecom-X-Parte2.git
- Instale as bibliotecas necessárias:
pip install pandas numpy scikit-learn imbalanced-learn statsmodels
- Execute o notebook Telecom_X_Parte2.ipynb no Google Colab ou Jupyter Notebook.
- Certifique-se de que o arquivo df_limpo.csv esteja no mesmo diretório.

🚀 Atualizações com Git
Para manter seu projeto atualizado:
git pull
git add .
git commit -m "Atualização do notebook e README"
git push

🧹 Preparação dos Dados
- Classificação das variáveis:
- Categóricas: InternetService, Contract, PaymentMethod, etc.
- Numéricas: MonthlyCharges, TotalCharges, tenure, etc.
- Codificação:
- Aplicado get_dummies() com drop_first=True para evitar multicolinearidade.
- A variável alvo Churn foi codificada como Churn_Yes (binária).
- Normalização:
- Utilizado StandardScaler para normalizar os dados antes da regressão logística.
- Separação dos dados:
- Divisão em treino e teste com train_test_split, mantendo a proporção de churn com stratify=y.

🔍 Análise de Multicolinearidade
- Aplicado o Variance Inflation Factor (VIF) para detectar variáveis colineares.
- Remoção de variáveis com VIF elevado ou redundância perfeita.
- Reavaliação após ajustes mostrou VIFs aceitáveis, garantindo estabilidade para modelos lineares.

📈 Modelagem Preditiva
Modelos utilizados:
- Regressão Logística
- Random Forest
Avaliação:
- Métricas como acurácia, ROC AUC, matriz de confusão e relatório de classificação.
- Dados de treino balanceados com SMOTE para lidar com desbalanceamento da variável alvo.

📊 Exemplos de Insights
- Clientes com contratos mensais e serviços de fibra óptica apresentaram maior taxa de churn.
- Variáveis como MonthlyCharges e tenure mostraram forte correlação com a evasão.

⚙️ Instruções para Execução
- Clone o repositório:
git clone https://github.com/seu-usuario/Telecom-X-Parte2.git
- Instale as bibliotecas necessárias:
pip install pandas numpy scikit-learn imbalanced-learn statsmodels
- Execute o notebook Telecom_X_Parte2.ipynb no Google Colab ou Jupyter Notebook.
- Certifique-se de que o arquivo df_limpo.csv esteja no mesmo diretório.
- - Dados de treino balanceados com SMOTE para lidar com desbalanceamento da variável alvo.
 
  - 📊 Exemplos de Insights
- Clientes com contratos mensais e serviços de fibra óptica apresentaram maior taxa de churn.
- Variáveis como MonthlyCharges e tenure mostraram forte correlação com a evasão.

- ⚙️ Instruções para Execução
1. Clone o repositório:
  Bash  git clone https://github.com/seu-usuario/Telecom-X-Parte2.git

2. Instale as bibliotecas necessárias:
  Baash  pip install pandas numpy scikit-learn imbalanced-learn statsmodels
3. Execute o notebook Telecom_X_Parte2.ipynb no Google Colab ou Jupyter Notebook.
4. Certifique-se de que o arquivo df_limpo.csv esteja no mesmo diretório.

🚀 Atualizações com Git
Para manter seu projeto atualizado:
git pull
git add .
git commit -m "Atualização do notebook e README"
git push





