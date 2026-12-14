# Classificação de transações com Python e Streamlit

Protótipo didático que conecta o treinamento de uma regressão logística a uma interface de previsão. O estudo usa cinco transações simuladas para demonstrar o fluxo de dados entre os dois programas.

## Como funciona

1. [Treinamento](treinar_modelo_fraude.py) — o script monta um DataFrame com Pandas, separa quatro atributos do rótulo de fraude e ajusta um modelo do scikit-learn.
2. **Persistência** — o treinamento grava o modelo localmente em `modelo_fraude.pkl`.
3. [Interface](app.py) — o Streamlit recebe valor em dólares, tempo de conta em meses, número de transações em 30 dias e país de origem. O aplicativo usa essas entradas para estimar a classe da transação.

## Execução local

Em uma cópia de estudo, com um ambiente virtual Python ativo, revise os scripts e gere seu próprio arquivo de modelo antes de iniciar a interface. O treinamento sobrescreve o arquivo local. Carregue apenas arquivos pickle de origem confiável.

~~~sh
python -m pip install -r requirements.txt
python treinar_modelo_fraude.py
python -m streamlit run app.py
~~~

## Limites do experimento

O ajuste usa as cinco linhas disponíveis, sem conjunto de teste independente. A opção “Outros” da interface também não aparece nos exemplos de treinamento. Esses dados não permitem estimar o desempenho em transações reais. O projeto não deve orientar decisões financeiras.

Uma próxima avaliação exigiria uma amostra representativa, separação temporal entre treino e teste e análise de precisão, recall e falsos positivos.

[Voltar ao portfólio](https://github.com/diegohgama)
