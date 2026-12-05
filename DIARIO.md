# Diário de trabalho

## 2026-11-16 (horário não registrado) — Estrutura inicial do repositório

- **O que tentamos:** organizamos a estrutura inicial a partir dos requisitos do enunciado; ainda não houve exploração nem treinamento de modelos.
- **O que deu errado:** nada foi executado nesta sessão que permita registrar falhas experimentais.
- **O que decidimos:** usar o dataset UCI Phishing indicado no enunciado e preparar o projeto para uma tarefa de classificação. A pergunta exata e a variável-alvo serão confirmadas inspecionando os dados.
- **Por que:** o enunciado identifica esse dataset, e exige que a definição preditiva e as decisões de preparação sejam sustentadas pela análise.

## 2026-12-05 12:39 (America/Sao_Paulo) — Pergunta preditiva e inspeção inicial do dataset

- **O que tentamos:** lemos o enunciado e os documentos iniciais do repositório; inspecionamos o pacote UCI e a base Training Dataset.arff. A base tem 11.055 observações, 30 atributos e a coluna-alvo Result. Encontramos 4.898 rótulos -1 (phishing), 6.157 rótulos 1 (legítimo) e nenhum marcador de valor ausente. Também verificamos repetições de linhas e associações univariadas preliminares entre atributos e alvo.
- **O que deu errado:** a primeira tentativa de ler o documento de atributos como XML direto falhou porque DOCX é um arquivo compactado; a leitura foi refeita a partir do XML interno. Ainda não houve treinamento nem avaliação de modelos.
- **O que decidimos:** usar Training Dataset.arff como base principal e manter junto o documento Phishing Websites Features.docx. O arquivo .old.arff ficará fora da análise por ter 2.456 observações e codificação diferente. A pergunta central será: “Qual combinação de atributos e modelo de classificação oferece o melhor equilíbrio entre detectar sites de phishing e evitar falsos alertas, usando menos atributos que o conjunto completo?”. A tarefa preditiva subjacente é classificar cada registro como phishing ou legítimo. O benchmark comparará o conjunto completo com subconjuntos reduzidos; recall de phishing, falsos positivos e quantidade de atributos orientarão a comparação.
- **Por que:** detecção de phishing é um problema real, e reduzir indicadores pode simplificar um classificador; porém, a base não mede custo de coleta, então número de atributos será tratado apenas como medida de simplificação. A inspeção de associações foi preliminar e feita sobre a base completa; ela não será usada para escolher atributos. Qualquer seleção formal deverá ocorrer dentro da validação cruzada, e o teste será reservado para a avaliação final.

## 2026-12-05 17:35 (America/Sao_Paulo) — Exploração inicial dos dados

- **O que tentamos:** criamos o notebook 01_exploracao.ipynb para conferir a estrutura da base, os tipos e categorias, a distribuição de Result, valores ausentes, repetições e relações descritivas de cinco atributos com o alvo.
- **O que deu errado:** o kernel Jupyter não iniciou no ambiente; a execução por nbclient ficou parada antes das células. Na execução direta, a célula do resumo inicialmente não calculava a tabela de classes; corrigimos isso e executamos as células sem erros, salvando os resultados no notebook.
- **O que decidimos:** manter os registros repetidos por enquanto, sem presumir que representem o mesmo site, pois a base não fornece identificadores. Nenhum atributo foi removido e nenhum modelo foi treinado nesta etapa.
- **Por que:** a exploração precisa descrever o conjunto antes da preparação. A seleção de atributos e a análise de seu efeito serão feitas dentro da validação cruzada, para não escolher colunas usando a avaliação final.

## 2026-12-05 20:11 (America/Sao_Paulo) — Preparação dos dados

- **O que tentamos:** criamos 02_preparacao.ipynb para separar atributos e alvo, definir os rótulos da classe positiva e reservar o conjunto de teste.
- **O que deu errado:** nada falhou na execução. A divisão agrupada resultou em aproximadamente 80% para treino e 20% para teste, mantendo cada combinação idêntica de atributos em apenas um conjunto.
- **O que decidimos:** não imputar valores ausentes, manter os códigos originais dos 30 atributos, recodificar phishing como 1 e legítimo como 0, e usar uma divisão agrupada e estratificada com cinco folds e seed 42. O escalonamento será usado em pipelines para modelos sensíveis à escala; árvores não serão escalonadas.
- **Por que:** não há dados ausentes; o código original já representa níveis discretos; e o agrupamento evita que linhas com os mesmos atributos apareçam no treino e no teste. O scaler e a seleção de atributos precisam ser ajustados dentro de cada fold para evitar vazamento.
