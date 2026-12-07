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

## 2026-12-05 20:43 (America/Sao_Paulo) — Etapa 3.1: modelo linear

- **O que tentamos:** criamos `03_1_modelo_linear.ipynb` para avaliar o primeiro modelo exigido, uma regressão logística. Repetimos a leitura e a divisão da Etapa 2, mantendo o teste reservado, e rodamos validação cruzada agrupada com cinco folds apenas no treino. Comparamos a configuração padrão com uma grade de `C` (0,01; 0,1; 1; 10) e `class_weight` (None e balanced), escolhendo pelo F1 da classe phishing. Também registramos recall de phishing, taxa de falsos positivos, precisão, ROC AUC e acurácia.
- **O que deu errado:** o Python do sistema não tinha scikit-learn; o notebook foi executado no ambiente conda `orange3`, que já trazia as bibliotecas. A reprodução da divisão nesse ambiente gerou 8.843 registros de treino e 2.212 de teste, contra 8.841 e 2.214 salvos na Etapa 2; o procedimento e a semente são os mesmos, e a diferença de dois registros é atribuída à versão do scikit-learn. A busca também não melhorou o F1 de forma expressiva: a configuração padrão ficou em 0,917 e a melhor em 0,918, com a taxa de falsos positivos subindo de 0,054 para 0,060.
- **O que decidimos:** manter o melhor ajuste por F1 (`C=0,01`, `class_weight=balanced`) como referência do modelo linear, sem usar o teste. Registramos os resultados parciais no `RELATORIO.md` e atualizamos o `README.md` e o índice dos notebooks. A escolha de atributos continua pendente e será avaliada nas próximas etapas.
- **Por que:** o modelo linear é o primeiro dos quatro tipos exigidos e serve de referência simples para comparar com árvore, conjunto e escolha livre. Como as diferenças entre os ajustes são pequenas, não faz sentido aumentar a grade nem tocar no teste; o ganho deve vir da comparação entre modelos e da redução de atributos.

## 2026-12-05 21:06 (America/Sao_Paulo) — Etapa 3.2: árvore de decisão

- **O que tentamos:** criamos `03_2_modelo_arvore.ipynb` para avaliar o segundo modelo exigido, uma árvore de decisão. Reutilizamos a leitura, a divisão agrupada e as métricas da Etapa 3.1, sem escalonamento, e rodamos validação cruzada com cinco folds apenas no treino. Comparamos a árvore padrão com uma grade de `max_depth` (3, 5, 7, 10 e None), `min_samples_leaf` (1, 5 e 10) e `class_weight` (None e balanced), escolhendo pelo F1 da classe phishing. Também registramos profundidade, número de folhas e importância dos atributos.
- **O que deu errado:** a árvore padrão, sem limite de profundidade, teve taxa de falsos positivos de 0,079 e ROC AUC de 0,931, pior que o modelo linear nesses dois aspectos. Mesmo após a busca, o melhor ajuste (`max_depth=10`, `min_samples_leaf=1`) elevou o F1 para 0,924 e reduziu os falsos positivos para 0,067, mas o ROC AUC ficou em 0,963, ainda abaixo do linear (0,977). A execução não teve erro; a limitação é de desempenho. Além disso, três configurações empataram em F1 0,924, então a escolha da melhor dependeu do desempate da busca; a alternativa com `max_depth=None` e `min_samples_leaf=10` tinha FPR menor (0,053), mas recall também menor (0,916).
- **O que decidimos:** manter a árvore de profundidade 10 como referência da categoria, sem usar o teste. Registramos os resultados no `RELATORIO.md` e atualizamos o `README.md`. A busca de hiperparâmetros agora está feita em dois modelos, como o enunciado pede.
- **Por que:** a árvore captura relações não lineares e serve de contraponto ao modelo linear; comparar recall, falsos positivos e ROC AUC mostra o trade-off entre os dois. O próximo passo é o método de conjunto, que pode reduzir a variância da árvore.

## 2026-12-06 14:01 (America/Sao_Paulo) — Reexecução dos modelos com versão fixada

- **O que tentamos:** fixamos `scikit-learn==1.7.2` em `requirements.txt` e reexecutamos os notebooks linear e de árvore com essa versão. As saídas registram a versão usada, e ambos passaram a usar 8.841 registros no treino, mantendo 2.214 para o teste reservado.
- **O que deu errado:** a execução via Jupyter não retornou; reexecutamos as células diretamente, em sequência e com um worker, salvando as novas saídas nos notebooks.
- **O que decidimos:** atualizar o relatório com os resultados recalculados e manter o teste sem uso. Com a versão fixada, a configuração escolhida para a árvore mudou para `max_depth=None`, `min_samples_leaf=1` e `class_weight=balanced`.
- **Por que:** usar a mesma versão nas etapas torna a divisão reproduzível e elimina a diferença anterior de dois registros entre preparação e modelagem.

## 2026-12-06 15:33 (America/Sao_Paulo) — Etapa 3.3: floresta aleatória

- **O que tentamos:** criamos `03_3_modelo_conjunto.ipynb` com uma floresta aleatória. Avaliamos a configuração padrão e uma grade pequena de número de árvores, profundidade e balanceamento, usando validação cruzada agrupada de cinco folds somente no treino.
- **O que deu errado:** nada falhou; a busca levou alguns minutos porque treinou várias florestas nos folds. O conjunto de teste permaneceu reservado.
- **O que decidimos:** manter a melhor configuração por F1 (`n_estimators=200`, `max_depth=None`, `class_weight=balanced`) como referência do método de conjunto. O melhor F1 médio foi 0,947, com recall 0,941 e taxa de falsos positivos 0,038.
- **Por que:** a floresta é o método de conjunto exigido pelo trabalho e permite comparar várias árvores com os modelos linear e de árvore já avaliados. A comparação final ainda depende do modelo de escolha livre e da análise com menos atributos.

## 2026-12-06 21:22 (America/Sao_Paulo) — Etapa 3.4: SVM com kernel RBF

- **O que tentamos:** avaliamos um SVM com escalonamento em Pipeline, validação cruzada agrupada de cinco folds e uma busca pequena de `C`, `gamma` e balanceamento. A configuração padrão obteve F1 0,933; a melhor busca obteve F1 0,941, recall 0,939 e taxa de falsos positivos 0,046.
- **O que deu errado:** a primeira tentativa de instalar `scikit-learn` no ambiente isolado falhou por falta de acesso à rede. Com autorização para baixar dependências, instalamos a versão já fixada no projeto em `/tmp` e executamos o notebook. O conjunto de teste não foi usado.
- **O que decidimos:** registrar `C=10`, `gamma=scale` e `class_weight=None` como melhor configuração por F1. Mantivemos o modelo nos 30 atributos; a comparação de subconjuntos e a avaliação final continuam pendentes.
- **Por que:** o SVM com kernel RBF atende ao modelo de escolha livre e acrescenta uma comparação não linear. A busca melhorou o recall e o F1 sem alterar a taxa média de falsos positivos em relação à configuração padrão.

## 2026-12-06 22:27 (America/Sao_Paulo) — Avaliação final no teste

- **O que tentamos:** ajustamos no treino a floresta aleatória selecionada pela validação cruzada e avaliamos o teste uma única vez. O resultado foi F1 0,946, recall 0,953 e taxa de falsos positivos 0,047.
- **O que deu errado:** nada falhou. O teste manteve 2.214 observações e não compartilha padrões de atributos com o treino.
- **O que decidimos:** registrar as métricas e a matriz de confusão em `04_avaliacao_final.ipynb` e `RELATORIO.md`. O teste não será reutilizado.
- **Por que:** a floresta teve o melhor F1 médio na validação cruzada; a avaliação no teste estima seu desempenho em dados reservados sem participar da seleção do modelo.

## 2026-12-06 22:42 (America/Sao_Paulo) — Comparação de subconjuntos de atributos

- **O que tentamos:** comparamos 5, 10, 15, 20 e 30 atributos usando informação mútua dentro de cada fold e a floresta selecionada. A validação cruzada agrupada manteve os padrões repetidos no mesmo fold.
- **O que deu errado:** nada falhou. O maior F1 ficou com os 30 atributos; o subconjunto de 20 teve F1 0,941 e taxa de falsos positivos 0,045.
- **O que decidimos:** recomendar 20 atributos como compromisso: 33% menos atributos, com pequena redução no recall e F1. Registramos os nomes selecionados e os resultados em `05_otimizacao_atributos.ipynb` e `RELATORIO.md`. O teste permaneceu fechado nesta etapa.
- **Por que:** o projeto busca simplificar o conjunto sem perder muito desempenho. A validação cruzada mostrou que 20 atributos preservam métricas próximas às dos 30; os subconjuntos menores aumentaram mais os falsos positivos.

## 2026-12-06 23:24 (America/Sao_Paulo) — Correção do relatório

- **O que tentamos:** conferimos a quantidade de observações de treino registrada na seção 8.1 do relatório.
- **O que deu errado:** o texto dizia 8.843, divergindo da divisão usada nos notebooks.
- **O que decidimos:** corrigir o valor para 8.841; nenhuma análise ou resultado foi alterado.
- **Por que:** 8.841 é a quantidade da divisão reproduzida com `scikit-learn==1.7.2`.

## 2026-12-06 23:45 (America/Sao_Paulo) — Teste do modelo reduzido

- **O que tentamos:** avaliamos uma vez a floresta fixa de 20 atributos no mesmo conjunto de teste usado para a floresta de 30 atributos. O modelo de 20 teve F1 0,946, acurácia 0,953, recall 0,955 e taxa de falsos positivos 0,050.
- **O que deu errado:** nada falhou. O modelo de 20 detectou dois phishing a mais e gerou três falsos positivos a mais que o de 30.
- **O que decidimos:** registrar a comparação pareada em `06_avaliacao_reduzido_teste.ipynb` e `RELATORIO.md`. Os parâmetros e atributos estavam fixados antes do teste; não faremos novos ajustes com esses resultados.
- **Por que:** os dois modelos usam os mesmos casos de teste, o que permite comparar diretamente o desempenho com 33% menos atributos.
