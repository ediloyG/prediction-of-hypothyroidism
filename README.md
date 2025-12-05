# Predição de Hipotireoidismo com Machine Learning

Este projeto apresenta o desenvolvimento de um modelo de classificação binária para identificar casos de hipotireoidismo a partir de dados laboratoriais e informações clínicas. O objetivo é avaliar diferentes algoritmos de Machine Learning, realizar tratamento de dados clínicos reais, lidar com desbalanceamento e validar o desempenho de forma estatisticamente robusta.

## 📂 Dataset Utilizado

O conjunto de dados é composto por pacientes com exames hormonais tireoidianos e atributos auxiliares. As principais variáveis incluem:

- TSH
- T3
- TT4
- T4U
- FTI
- Informações clínicas auxiliares (sexo, uso de medicação, referral source etc.)

A variável alvo é binária:

- 1 → paciente com hipotireoidismo
- 0 → paciente saudável

---

## 🧹 Pré-processamento

As etapas principais incluem:

1. Remoção de caracteres não numéricos e conversão para tipo numérico.
2. Criação de flags indicando exames ausentes (`*_missing`), preservando informação clínica.
3. Imputação de valores faltantes com mediana.
4. Codificação de variáveis categóricas (One-Hot Encoding).
5. Divisão entre treino e teste com estratificação.
6. Tratamento de desbalanceamento com SMOTE aplicado apenas no treino ou dentro do pipeline.

---

## ⚙️ Modelos Avaliados

- Logistic Regression
- Decision Tree
- Random Forest
- XGBoost

Métricas analisadas:

- Recall
- Precision
- F1-Score
- Matriz de Confusão

---

## 📊 Validação e Robustez

Foi utilizada validação cruzada estratificada com 5 dobras, com SMOTE dentro do pipeline:

**Resultado final:**

F1 médio: 0.9974  
Desvio padrão: 0.0010

Esses resultados indicam:

- Alta sensibilidade e precisão
- Estabilidade entre folds
- Baixa probabilidade de overfitting
- Métrica clinicamente relevante

---

## 🏥 Interpretação Clínica

- **TSH foi a variável mais importante**, consistente com fisiologia da tireoide.
- TT4, FTI e T3 complementam o diagnóstico em casos sutis.
- Flags de exames ausentes carregam informação sobre triagem clínica.
- A matriz de confusão mostrou **ausência de falsos positivos e poucos falsos negativos**, o que é essencial em cenários médicos.

O modelo demonstra potencial para uso como ferramenta de triagem clínica ou apoio à decisão.

---

## 📈 Comparação dos Modelos

| Modelo              | Recall     | F1      |
|---------------------|------------|---------|
| Decision Tree       | 0.9970     | 0.9978  |
| XGBoost             | 0.9955     | 0.9977  |
| Random Forest       | 0.9940     | 0.9970  |
| Logistic Regression | 0.9850     | 0.9858  |

Apesar da Decision Tree ter pontuado levemente mais alto, o XGBoost apresentou maior **robustez e generalização**, sendo o modelo ideal para uso clínico.

---

## 🧬 Conclusão Técnica

O projeto demonstra que modelos baseados em árvores são extremamente eficazes na detecção de hipotireoidismo utilizando exames laboratoriais. A combinação de XGBoost com SMOTE obteve desempenho expressivo e estável, reforçando a confiabilidade do modelo para triagem clínica.

Recomenda-se validação externa antes de uso em hospitais ou laboratórios com dados diferentes.

---

## 🛠️ Tecnologias Utilizadas

- Python
- Pandas
- NumPy
- Scikit-Learn
- Imbalanced-Learn (SMOTE)
- XGBoost
- Matplotlib / Seaborn

---

## 📜 Licença

Uso educacional e demonstrativo.  
Desenvolvido para fins acadêmicos e portfólio.