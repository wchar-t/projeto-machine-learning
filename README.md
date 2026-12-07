# Projeto de Machine Learning — G2

## Problema

Este projeto compara classificadores e subconjuntos de atributos para a detecção de sites de phishing.

**Pergunta central:** Qual combinação de atributos e modelo de classificação oferece o melhor equilíbrio entre detectar sites de phishing e evitar falsos alertas, usando menos atributos que o conjunto completo?

A tarefa preditiva é uma classificação binária de cada observação: prever a coluna Result a partir dos 30 atributos. No arquivo utilizado, Result = -1 indica phishing e Result = 1 indica site legítimo.

## Grupo

- João Pedro
- Taylanne

## Dados

O projeto usa o conjunto [Phishing Websites, da UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/327/phishing), dataset 327, sob licença CC BY 4.0. Os arquivos selecionados estão em data/raw/:

- Training Dataset.arff: 11.055 observações, 30 atributos e a coluna-alvo Result.
- Phishing Websites Features.docx: descrição dos atributos.

Na base, 4.898 registros têm Result = -1 e 6.157 têm Result = 1. A inspeção inicial não encontrou valores ausentes. O arquivo .old.arff do pacote original não foi incluído na análise porque tem menos observações e uma codificação diferente.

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

- `notebooks/`: exploração, preparação, modelagem e avaliação, em ordem. As Etapas 1 e 2 estão em `01_exploracao.ipynb` e `02_preparacao.ipynb`; a Etapa 3 compara regressão logística (`03_1_modelo_linear.ipynb`), árvore de decisão (`03_2_modelo_arvore.ipynb`), floresta aleatória (`03_3_modelo_conjunto.ipynb`) e SVM com kernel RBF (`03_4_modelo_svm.ipynb`). A avaliação do teste está em `04_avaliacao_final.ipynb` e `06_avaliacao_reduzido_teste.ipynb`; a comparação de subconjuntos, em `05_otimizacao_atributos.ipynb`.
- `data/raw/`: dados originais locais.
- `data/processed/`: dados preparados localmente.
- `RELATORIO.md`: decisões, procedimentos e resultados da análise.
- `DIARIO.md`: registro datado de cada sessão de trabalho.

## Plano de análise

Comparamos os quatro tipos de modelo exigidos. Como análise complementar, comparamos o conjunto completo e subconjuntos de 5, 10, 15 e 20 atributos, fazendo a seleção dentro de cada fold de validação cruzada. Os ajustes de hiperparâmetros foram buscados nos quatro modelos.

A avaliação dá destaque ao recall de phishing e à taxa de falsos positivos em sites legítimos, além de precisão e F1. O número de atributos é uma medida de simplificação; o dataset não informa o custo real de coletar cada atributo. Os dois candidatos finais, com 30 e 20 atributos, foram avaliados uma vez cada no mesmo teste, sem ajustes posteriores.

As decisões de preparação, os resultados e as instruções finais serão documentados conforme o trabalho avançar. A análise se refere a este conjunto de dados e não demonstra, por si só, o desempenho de um detector em sites atuais.
