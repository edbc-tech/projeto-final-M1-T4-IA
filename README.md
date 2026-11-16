# 🛠️ Detector de Falhas Industriais: Sistema de Manutenção Preditiva Industrial

Este repositório contém o desenvolvimento de uma solução de Inteligência Artificial voltada para a **Manutenção Preditiva** de maquinários industriais, visando antecipar falhas operacionais e otimizar os planos de manutenção da empresa.

## 📋 Escopo do Projeto e Problema Resolvido

No ambiente industrial, paradas não planejadas de máquinas resultam em altos custos de ociosidade, atrasos na linha de produção e custos elevados com reparos emergenciais. O **Detector de Falhas Industriais** resolve esse problema ao classificar em tempo real se uma máquina está sob risco iminente de falha com base em sensores físicos (temperatura, rotação, torque e desgaste de ferramenta).

### Principais Etapas da Solução:
1. **Análise Exploratória (EDA):** Identificação de desbalanceamento severo na variável alvo (apenas 3.39% de falhas) e mapeamento das correlações físicas de causa e efeito.
2. **Tratamento de Dados:** Imputação estatística inteligente (Média/Mediana), remoção estratégica e clipping (Winsorization) de outliers, e codificação ordinal da feature de tipo de maquinário.
3. **Engenharia de Recursos:** Criação da variável combinada de `potencia` (torque × rotação) para enriquecer o aprendizado.
4. **Balanceamento de Classes:** Aplicação de SMOTE (Synthetic Minority Over-sampling Technique) para sanar o desbalanceamento das falhas nos dados de treino.
5. **Modelagem e Avaliação:** Pipeline comparativo de Machine Learning utilizando algoritmos KNN e Random Forest.

---

## 🛠️ Tecnologias e Técnicas Utilizadas

- **Linguagem Principal:** Python 3
- **Bibliotecas de Manipulação e Visualização:** `pandas`, `numpy`, `seaborn`, `matplotlib`
- **Machine Learning & Pré-processamento:** `scikit-learn` (`StandardScaler`, `train_test_split`, `KNeighborsClassifier`, `RandomForestClassifier`)
- **Tratamento de Desbalanceamento:** `imbalanced-learn` (`SMOTE`)
- **Métricas de Avaliação:** Acurácia

### Análise de Correlação e Distribuição
O projeto baseou-se fortemente no comportamento das variáveis para as tomadas de decisão de engenharia (como a correlação negativa de -0.88 entre torque e velocidade de rotação).

---

## 🚀 Como Executar o Projeto

### 1. Pré-requisitos
Certifique-se de ter o Python 3.14.4 instalado em sua máquina ou em um ambiente virtual.

### 2. Clonar o Repositório e Instalar Dependências
```bash
git clone https://github.com/edbc-tech/projeto-final-M1-T4-IA
cd projeto-final-M1-T4-IA
pip install pandas numpy seaborn matplotlib scikit-learn imbalanced-learn
```

### 3. Execução do Pipeline
Certifique-se de que o arquivo de dados `manutencao_preditiva.csv` está no mesmo diretório do script ou notebook e execute:
```bash
python detector_falhas.ipynb
```

---

## 📈 Resultados Obtidos

Após o ajuste de hiperparâmetros e combate ao sobreajuste (overfitting):
- **K-Nearest Neighbors (KNN com K=1):** Alcançou **91.61%** de acurácia nos dados de teste.
- **Random Forest (max_depth=None):** Alcançou **94.49%** de acurácia nos dados de teste, mostrando-se muito mais estável, robusto a correlações complexas e ideal para implantação em produção.

---

## 🔮 Próximas Melhorias

- [ ] Implementar busca de hiperparâmetros automatizada com `GridSearchCV` ou `RandomizedSearchCV`.
- [ ] Testar modelos de Boosting mais avançados, como **XGBoost** ou **LightGBM**.
- [ ] Desenvolver uma API Flask/FastAPI para expor o modelo como serviço (Endpoint de Predição).
- [ ] Criar uma interface web amigável em **Streamlit** para monitoramento industrial em tempo real.
