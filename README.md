# Análise Boston Housing

Análise exploratória e modelagem preditiva com a base **Boston Housing**, em notebook.

## Problema resolvido

Explorar relações entre atributos de imóveis e estimar valores com uma abordagem básica de regressão linear.

## Abordagem

- carga da base de exemplo Boston Housing;
- exploração inicial com `pandas`, `seaborn` e `matplotlib`;
- geração de relatório automático (`pandas-profiling`);
- separação treino/teste;
- treinamento de regressão linear e avaliação do erro de previsão.

## Stack

- Python 3.10+
- Jupyter Notebook
- pandas
- seaborn
- numpy
- scikit-learn (**< 1.2**)
- pandas-profiling

## Compatibilidade e dados

A base vem embutida via `sklearn.datasets.load_boston` — **não há arquivo externo para baixar**.
Atenção: `load_boston` foi **removido no scikit-learn ≥ 1.2**. Por isso o `requirements.txt`
fixa `scikit-learn<1.2`, garantindo que o notebook rode sem alterações em qualquer máquina.
(O `pandas-profiling` foi posteriormente renomeado para `ydata-profiling`; a versão fixada ainda funciona.)

## Como executar

```bash
# 1. ambiente virtual
python -m venv .venv
.venv\Scripts\activate          # Windows
# source .venv/bin/activate     # Linux/macOS

# 2. dependências (o pino scikit-learn<1.2 é importante)
pip install -r requirements.txt

# 3. abra o notebook
jupyter notebook notebooks/analise-boston-housing.ipynb
```

Execute as células em ordem.

## Resultado esperado

Tabelas exploratórias, relatório automatizado da base e comparação entre valores reais e previstos pelo modelo.
