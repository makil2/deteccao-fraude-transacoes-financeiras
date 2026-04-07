# Detecção de Fraude em Transações Financeiras com Machine Learning

Este projeto foi desenvolvido como parte do desafio final da DIO. O objetivo é criar um modelo de classificação capaz de identificar transações fraudulentas com alta precisão e explicabilidade.

## 🛠️ Tecnologias e Ferramentas
* **Linguagem:** Python
* **Bibliotecas:** Pandas, Scikit-Learn, XGBoost, Matplotlib
* **Explicabilidade:** SHAP (SHapley Additive exPlanations)
* **Ambiente:** Google Colab

## 🚀 Metodologia
1. **Análise Exploratória:** Tratamento de dados e verificação de desbalanceamento de classes.
2. **Modelagem:** Implementação do `XGBClassifier` e `RandomForestClassifier`.
3. **Otimização:** Uso de `GridSearchCV` para encontrar os melhores hiperparâmetros focando em **Recall** (minimização de falsos negativos).
4. **Interpretabilidade:** Uso da biblioteca SHAP para entender quais variáveis (features) mais influenciaram a detecção de anomalias.

## 📊 Resultados
O modelo final apresentou um desempenho sólido, permitindo identificar padrões de comportamento suspeitos em transações de cartão de crédito. As visualizações do SHAP incluídas no notebook demonstram a transparência do modelo.

## ⚖️ Licença
Este projeto está sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE) para mais detalhes.

---
Desenvolvido por [João Paulo](https://github.com/makil2)
