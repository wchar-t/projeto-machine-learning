# Projeto de Machine Learning — G2

## Problema

Este projeto investiga uma tarefa de **classificação** usando o conjunto de dados [Phishing Websites, da UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/327/phishing). A pergunta preditiva, a variável-alvo e a definição operacional de cada classe serão documentadas após a inspeção dos dados.

## Grupo

- João Pedro
- Taylanne

## Dados

O dataset foi escolhido a partir do enunciado do trabalho. Consulte a página da UCI para obter os dados e registrar aqui o arquivo utilizado, sua versão e eventuais instruções de acesso. Arquivos locais de dados ficam em `data/raw/` e não são versionados por padrão.

## Como executar

Requer Python 3.10 ou superior.

```bash
python -m venv .venv
```

Ative o ambiente virtual e instale as dependências:

```bash
# Windows PowerShell
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

```bash
# Linux/macOS
source .venv/bin/activate
pip install -r requirements.txt
```

Inicie o Jupyter e execute os notebooks de `notebooks/` em ordem numérica:

```bash
jupyter lab
```

## Organização

- `notebooks/`: exploração, preparação, modelagem e avaliação, em ordem.
- `data/raw/`: dados originais locais.
- `data/processed/`: dados preparados localmente.
- `RELATORIO.md`: análise completa e resultados finais.
- `DIARIO.md`: registro datado de cada sessão de trabalho.

## Plano de análise

O trabalho incluirá exploração dos dados, tratamento justificado de valores ausentes e variáveis, escalonamento quando adequado, pelo menos quatro modelos (linear, árvore de decisão, conjunto e escolha livre), validação cruzada, busca de hiperparâmetros em pelo menos dois modelos e avaliação no conjunto de teste uma única vez. As métricas serão escolhidas após confirmar a distribuição e o significado das classes.

Os resultados e as instruções finais serão preenchidos conforme a análise for realizada.
