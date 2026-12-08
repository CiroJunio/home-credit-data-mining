# Home Credit Data Mining Pipeline

Projeto de mineracao de dados e engenharia de atributos baseado na versao de apresentacao do notebook (`notebook3789db7ea6.ipynb`), focado em clareza de pipeline, integridade de dados e interpretacao dos resultados.

## Estrutura do Repositorio

- `notebooks/home_credit_presentation.ipynb`: versao de apresentacao com exploracao, preparacao, engenharia de features e avaliacao.
- `src/`: espaco reservado para modulos Python reutilizaveis extraidos do notebook.
- `.gitignore`: bloqueia datasets pesados, ambientes virtuais e checkpoints do Jupyter.

## Como Reproduzir Localmente

1. Crie e ative um ambiente virtual Python no WSL2:
   `python3 -m venv .venv && source .venv/bin/activate && pip install -U pip jupyter pandas numpy scikit-learn`
2. Abra o notebook:
   `jupyter notebook notebooks/home_credit_presentation.ipynb`
