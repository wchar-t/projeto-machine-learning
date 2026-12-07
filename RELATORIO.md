# Relatório — Projeto de Machine Learning G2

## 1. Resumo

Comparamos quatro classificadores para detectar phishing na base da UCI, usando validação cruzada agrupada. A floresta aleatória com 30 atributos obteve o maior F1 médio (0,947). Como compromisso de simplificação, recomendamos 20 atributos (F1 0,941 e 33% menos atributos). No teste, os dois candidatos tiveram F1 0,946 e acurácia 0,953.

## 2. Problema e pergunta preditiva

**Pergunta central:** Qual combinação de atributos e modelo de classificação oferece o melhor equilíbrio entre detectar sites de phishing e evitar falsos alertas, usando menos atributos que o conjunto completo?

**Tarefa preditiva:** classificação binária por observação. A unidade é um registro de site descrito por atributos já extraídos; a previsão usa os 30 atributos do conjunto e tem como alvo a coluna Result. No arquivo principal, Result = -1 significa phishing e Result = 1 significa site legítimo.

O estudo compara o conjunto completo com subconjuntos reduzidos e observa seu efeito na detecção de phishing, nos falsos positivos e na quantidade de atributos.

## 3. Conjunto de dados

- **Fonte:** [UCI Machine Learning Repository — Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing)
- **Arquivo/versão utilizada:** Training Dataset.arff, incluído em data/raw/, e o documento Phishing Websites Features.docx para descrição dos atributos.
- **Número de linhas e atributos após leitura:** 11.055 observações, 30 atributos de entrada e 1 variável-alvo.
- **Descrição da variável-alvo e das classes:** Result = -1 para phishing (4.898 observações; 44,3%) e Result = 1 para site legítimo (6.157; 55,7%).
- **Valores ausentes:** nenhum marcador de ausência encontrado na leitura inicial.
- **Licença e condições de uso:** CC BY 4.0; atribuir a UCI e aos autores do conjunto. DOI: 10.24432/C51W2X.
- **Arquivo não utilizado:** .old.arff, com 2.456 observações e codificação diferente.

## 4. Exploração dos dados

### 4.1 Estrutura e tipos

Conforme o documento de atributos, as colunas descrevem sinais do endereço/URL, links e formulários, comportamento de HTML/JavaScript, domínio e tráfego, reputação e relatórios estatísticos. A distribuição dos códigos por coluna está registrada em 01_exploracao.ipynb.

O arquivo principal é ARFF e contém 31 colunas no total: 30 atributos e Result. Os atributos são indicadores discretos, com categorias que incluem -1, 0 e 1; o valor 0 é uma categoria válida, não um valor ausente. A variável Result tem duas classes.

### 4.2 Valores ausentes

A leitura inicial não encontrou marcadores de ausência no arquivo principal. Essa verificação será reproduzida no notebook de exploração.

### 4.3 Distribuições e relações relevantes

A classe phishing corresponde a 44,3% dos registros; a classe legítima, a 55,7%. Uma triagem univariada preliminar apontou maior associação individual de SSLfinal_State e URL_of_Anchor com Result, seguidas por Prefix_Suffix, web_traffic e having_Sub_Domain. Essa triagem foi feita sobre a base completa e é apenas descritiva; não será usada para pré-selecionar atributos. A seleção será avaliada dentro da validação cruzada para evitar vazamento.

### 4.4 Inconsistências e observações inesperadas

Há 5.206 repetições adicionais de linhas completas: 5.849 linhas distintas entre as 11.055 observações. Existem 5.785 combinações distintas dos 30 atributos; 64 delas aparecem com os dois valores de Result, em 357 registros. Como não há identificador de site, não é possível concluir que linhas repetidas representem o mesmo site. Esse padrão será considerado ao planejar a divisão e interpretar as métricas.

## 5. Preparação dos dados

Não houve valores ausentes, portanto não aplicamos imputação. Mantemos os 30 atributos na codificação original -1, 0 e 1; o valor 0 é válido. O alvo é recodificado para y = 1 (phishing) e y = 0 (legítimo), deixando explícita a classe positiva.

O escalonamento é específico por modelo: StandardScaler dentro de pipelines para o modelo linear e o SVM, ajustado somente dentro de cada fold de treino. Árvore de decisão e floresta usam os valores originais. A seleção de atributos é feita dentro do fluxo de validação. A quantidade de atributos é tratada como medida de simplificação, não como medida direta de custo de coleta.

Para comparar subconjuntos, usamos `SelectKBest` com informação mútua, ajustado dentro do Pipeline, e avaliamos 5, 10, 15, 20 e 30 atributos.

## 6. Metodologia de avaliação

- Estratégia de divisão treino/validação/teste: primeiro fold de StratifiedGroupKFold com cinco divisões, embaralhamento e random_state=42; 8.841 registros ficam no treino e 2.214 no teste reservado. Os grupos são as combinações idênticas dos 30 atributos.
- Validação cruzada: cinco folds de StratifiedGroupKFold somente no treino, mantendo cada combinação de atributos dentro de um único fold.
- Seleção de atributos: informação mútua dentro de cada fold; a busca compara 5, 10, 15, 20 e 30 atributos.
- Métricas e justificativa: priorizar recall para a classe phishing e acompanhar a taxa de falsos positivos em sites legítimos; usar precisão e F1 como métricas complementares.
- Controle do teste: avaliar uma vez cada candidato final, com os modelos e atributos fixados pela validação cruzada, sem novos ajustes após consultar os resultados.

## 7. Modelos e busca de hiperparâmetros

| Categoria obrigatória | Modelo escolhido | Espaço de busca / configuração |
|---|---|---|
| Linear | Regressão logística | `C` em {0,01; 0,1; 1; 10}; `class_weight` em {None, balanced}; StandardScaler no Pipeline; seleção pelo F1 da classe phishing |
| Árvore de decisão | Árvore de decisão (`DecisionTreeClassifier`) | `max_depth` em {3, 5, 7, 10, None}; `min_samples_leaf` em {1, 5, 10}; `class_weight` em {None, balanced}; sem escalonamento; seleção pelo F1 da classe phishing |
| Conjunto (floresta ou boosting) | Floresta aleatória (`RandomForestClassifier`) | `n_estimators` em {100, 200}; `max_depth` em {None, 10}; `class_weight` em {None, balanced}; sem escalonamento; seleção pelo F1 da classe phishing |
| Escolha livre | SVM com kernel RBF (`SVC`) | `C` em {0,1; 1; 10}; `gamma` em {`scale`; 0,01}; `class_weight` em {None, balanced}; StandardScaler no Pipeline; seleção pelo F1 da classe phishing |

A busca dos modelos linear, árvore, floresta e SVM está registrada nos notebooks `03_1_modelo_linear.ipynb` a `03_4_modelo_svm.ipynb`. O critério é o F1 da classe phishing, acompanhado de recall e taxa de falsos positivos.

## 8. Resultados

### 8.1 Modelo linear (regressão logística)

Validação cruzada agrupada com cinco folds, usando apenas o conjunto de treino (8.841 observações) e os 30 atributos. A busca variou `C` em {0,01; 0,1; 1; 10} e `class_weight` em {None, balanced}; o melhor ajuste pelo F1 da classe phishing foi `C=0,01` com `class_weight=balanced`.

| Métrica | Média | Desvio-padrão |
|---|---|---|
| Recall (phishing) | 0,914 | 0,006 |
| Taxa de falsos positivos | 0,065 | 0,016 |
| Precisão (phishing) | 0,920 | 0,019 |
| F1 (phishing) | 0,917 | 0,011 |
| ROC AUC | 0,978 | 0,003 |
| Acurácia | 0,926 | 0,011 |

A configuração padrão (`C=1`, sem balanceamento) teve recall 0,903, taxa de falsos positivos 0,058 e F1 0,915. A busca trouxe uma diferença pequena no F1 e elevou um pouco a taxa de falsos positivos. O modelo linear já separa bem as classes com os 30 atributos. Os maiores coeficientes absolutos foram de `URL_of_Anchor` e `SSLfinal_State`, os mesmos atributos que já apareciam com maior associação na exploração; isso é uma indicação inicial, não uma seleção definitiva. O conjunto de teste não foi usado.

### 8.2 Árvore de decisão

Validação cruzada agrupada com cinco folds, usando apenas o conjunto de treino (8.841 observações) e os 30 atributos, sem escalonamento. A busca variou `max_depth` em {3, 5, 7, 10, None}, `min_samples_leaf` em {1, 5, 10} e `class_weight` em {None, balanced}; o melhor ajuste pelo F1 foi `max_depth=None`, `min_samples_leaf=1` e `class_weight=balanced`.

| Métrica | Média | Desvio-padrão |
|---|---|---|
| Recall (phishing) | 0,931 | 0,017 |
| Taxa de falsos positivos | 0,063 | 0,019 |
| Precisão (phishing) | 0,923 | 0,017 |
| F1 (phishing) | 0,927 | 0,008 |
| ROC AUC | 0,940 | 0,007 |
| Acurácia | 0,935 | 0,007 |

O melhor ajuste foi uma árvore sem limite de profundidade e com balanceamento das classes. A árvore padrão, também sem limite de profundidade, mas sem balanceamento, teve recall 0,930, taxa de falsos positivos 0,069 e F1 0,922. Em comparação com o modelo linear, a árvore teve recall e F1 maiores (0,931 e 0,927 contra 0,914 e 0,917), taxa de falsos positivos ligeiramente menor (0,063 contra 0,065) e ROC AUC menor (0,940 contra 0,978). As maiores importâncias foram de `SSLfinal_State` (0,624) e `URL_of_Anchor` (0,108). O conjunto de teste não foi usado.

### 8.3 Floresta aleatória

Validação cruzada agrupada com cinco folds, usando apenas o conjunto de treino (8.841 observações) e os 30 atributos, sem escalonamento. A busca variou `n_estimators` em {100, 200}, `max_depth` em {None, 10} e `class_weight` em {None, balanced}; o melhor ajuste pelo F1 foi `n_estimators=200`, `max_depth=None` e `class_weight=balanced`.

| Métrica | Média | Desvio-padrão |
|---|---|---|
| Recall (phishing) | 0,941 | 0,012 |
| Taxa de falsos positivos | 0,038 | 0,011 |
| Precisão (phishing) | 0,953 | 0,010 |
| F1 (phishing) | 0,947 | 0,005 |
| ROC AUC | 0,992 | 0,001 |
| Acurácia | 0,953 | 0,004 |

A configuração padrão (100 árvores, sem limite de profundidade e sem balanceamento) teve recall 0,940, taxa de falsos positivos 0,040 e F1 0,945. A busca trouxe uma melhora pequena nessas métricas. As maiores importâncias foram de `SSLfinal_State` (0,325) e `URL_of_Anchor` (0,227). Entre os quatro modelos avaliados com os 30 atributos, a floresta apresenta o melhor F1 médio na validação cruzada. A análise dos subconjuntos está na seção 8.6, e a comparação dos candidatos no teste, na seção 8.7.

### 8.4 Modelo de escolha livre (SVM com kernel RBF)

Validação cruzada agrupada com cinco folds, usando o conjunto de treino (8.841 observações) e os 30 atributos. A busca variou `C` em {0,1; 1; 10}, `gamma` em {`scale`; 0,01} e `class_weight` em {None, balanced}. O melhor ajuste pelo F1 foi `C=10`, `gamma=scale` e `class_weight=None`.

| Métrica | Média | Desvio-padrão |
|---|---|---|
| Recall (phishing) | 0,939 | 0,010 |
| Taxa de falsos positivos | 0,046 | 0,017 |
| Precisão (phishing) | 0,944 | 0,019 |
| F1 (phishing) | 0,941 | 0,008 |
| ROC AUC | 0,985 | 0,004 |
| Acurácia | 0,948 | 0,009 |

A configuração padrão teve recall 0,924, taxa de falsos positivos 0,046 e F1 0,933. A busca aumentou recall e F1, mantendo a mesma taxa média de falsos positivos. O SVM fica abaixo da floresta aleatória em F1 (0,941 contra 0,947) nesta validação. O conjunto de teste não foi usado.

### 8.5 Avaliação única no teste — floresta com 30 atributos

Selecionamos a floresta aleatória pelo melhor F1 médio na validação cruzada. Ajustamos os parâmetros escolhidos no treino completo e avaliamos o teste uma única vez, com 2.214 observações e os 30 atributos.

| Métrica | Resultado no teste |
|---|---:|
| Recall (phishing) | 0,953 |
| Taxa de falsos positivos | 0,047 |
| Precisão (phishing) | 0,940 |
| F1 (phishing) | 0,946 |
| ROC AUC | 0,993 |
| Acurácia | 0,953 |

| | Previsto legítimo | Previsto phishing |
|---|---:|---:|
| Real legítimo | 1.193 | 59 |
| Real phishing | 45 | 917 |

A floresta com 30 atributos foi avaliada uma vez no teste com os parâmetros fixados pela validação cruzada. A versão reduzida foi avaliada uma vez na seção 8.7; nenhum ajuste foi feito após consultar os resultados.

### 8.6 Comparação de subconjuntos — análise complementar

Como análise complementar, comparamos os tamanhos de subconjunto usando a floresta aleatória selecionada anteriormente. A seleção por informação mútua foi ajustada dentro de cada fold de validação cruzada agrupada; o teste não foi usado.

| Atributos | Recall | Falsos positivos | Precisão | F1 | Desvio-padrão F1 | ROC AUC | Acurácia |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 5 | 0,940 | 0,075 | 0,910 | 0,924 | 0,007 | 0,979 | 0,932 |
| 10 | 0,935 | 0,071 | 0,916 | 0,925 | 0,010 | 0,982 | 0,933 |
| 15 | 0,937 | 0,055 | 0,934 | 0,935 | 0,002 | 0,986 | 0,942 |
| 20 | 0,937 | 0,045 | 0,944 | 0,941 | 0,002 | 0,990 | 0,947 |
| 30 | 0,941 | 0,038 | 0,953 | 0,947 | 0,005 | 0,992 | 0,953 |

O maior F1 ocorreu com os 30 atributos. Recomendamos 20 como compromisso: reduz o conjunto em 33%, com F1 0,941, recall 0,937 e taxa de falsos positivos 0,045. Os 20 atributos selecionados no treino completo são `having_IP_Address`, `URL_Length`, `Shortining_Service`, `having_At_Symbol`, `Prefix_Suffix`, `having_Sub_Domain`, `SSLfinal_State`, `Domain_registeration_length`, `Request_URL`, `URL_of_Anchor`, `Links_in_tags`, `SFH`, `Abnormal_URL`, `age_of_domain`, `DNSRecord`, `web_traffic`, `Page_Rank`, `Google_Index`, `Links_pointing_to_page` e `Statistical_report`.

O teste da seção 8.5 corresponde ao modelo com 30 atributos. A versão de 20 atributos foi fixada pela validação cruzada antes da comparação no teste.

### 8.7 Comparação dos candidatos no teste

Os dois modelos foram ajustados somente no treino e avaliados nos mesmos 2.214 registros. Cada candidato foi avaliado uma vez; não ajustamos os modelos após consultar os resultados.

| Métrica | 30 atributos | 20 atributos |
|---|---:|---:|
| Recall (phishing) | 0,953 | 0,955 |
| Taxa de falsos positivos | 0,047 | 0,050 |
| Precisão (phishing) | 0,940 | 0,937 |
| F1 (phishing) | 0,946 | 0,946 |
| ROC AUC | 0,993 | 0,991 |
| Acurácia | 0,953 | 0,953 |

Com 20 atributos, o modelo detectou 919 phishing e marcou 62 sites legítimos como phishing; com 30 atributos, detectou 917 phishing e marcou 59 legítimos. F1 e acurácia ficaram iguais após arredondamento. O modelo reduzido usa um terço menos atributos, com três falsos positivos a mais.

## 9. Discussão e limitações

A floresta com 30 atributos teve o melhor F1 médio. O subconjunto de 20 manteve métricas próximas e removeu um terço das variáveis; os subconjuntos de 5 e 10 aumentaram mais a taxa de falsos positivos. O número de atributos é apenas uma medida de simplificação, pois a base não informa o custo de coletá-los.

A comparação no teste cobre os dois candidatos fixados, 30 e 20 atributos. O resultado da versão reduzida foi consultado uma vez e não foi usado para novos ajustes. A seleção por informação mútua analisa cada atributo individualmente e pode não captar interações entre atributos. A base também é histórica e não demonstra, por si só, desempenho em sites atuais.

## 10. Conclusão

Para simplificar, recomendamos a floresta com 20 atributos: reduziu a contagem em 33%, manteve F1 e acurácia no teste após arredondamento e teve F1 médio 0,941 na validação cruzada. A versão completa teve a menor taxa de falsos positivos no teste (0,047 contra 0,050).

## 11. Reprodutibilidade

- `scikit-learn==1.7.2` está fixado em `requirements.txt` e foi usado nos quatro notebooks de modelo concluídos.

## Referências

- UCI Machine Learning Repository. [Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing).
