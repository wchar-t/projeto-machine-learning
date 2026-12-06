# Relatório — Projeto de Machine Learning G2

> Documento inicial. Preencher com os procedimentos, justificativas e resultados obtidos; não registrar conclusões antes da análise.

## 1. Resumo

<!-- Problema, abordagem e principais resultados. -->

## 2. Problema e pergunta preditiva

**Pergunta central:** Qual combinação de atributos e modelo de classificação oferece o melhor equilíbrio entre detectar sites de phishing e evitar falsos alertas, usando menos atributos que o conjunto completo?

**Tarefa preditiva:** classificação binária por observação. A unidade é um registro de site descrito por atributos já extraídos; a previsão usa os 30 atributos do conjunto e tem como alvo a coluna Result. No arquivo principal, Result = -1 significa phishing e Result = 1 significa site legítimo.

O estudo comparará o conjunto completo de atributos com subconjuntos reduzidos e observará o efeito sobre a detecção de phishing, os falsos positivos e a quantidade de atributos mantidos.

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

O escalonamento será específico por modelo: StandardScaler dentro de pipelines para o modelo linear e outros modelos sensíveis à escala, ajustado somente dentro de cada fold de treino. Árvore de decisão e floresta usarão os valores originais. A seleção de atributos também será feita dentro do fluxo de validação. A quantidade de atributos será tratada como medida de simplificação, não como medida direta de custo de coleta.

## 6. Metodologia de avaliação

- Estratégia de divisão treino/validação/teste: primeiro fold de StratifiedGroupKFold com cinco divisões, embaralhamento e random_state=42; 8.843 registros ficam no treino e 2.212 no teste reservado. Os grupos são as combinações idênticas dos 30 atributos. (A saída salva da Etapa 2 registrava 8.841/2.214; a diferença de dois registros é atribuída à versão do scikit-learn.)
- Validação cruzada: cinco folds de StratifiedGroupKFold somente no treino, mantendo cada combinação de atributos dentro de um único fold.
- Métricas e justificativa: priorizar recall para a classe phishing e acompanhar a taxa de falsos positivos em sites legítimos; usar precisão e F1 como métricas complementares.
- Controle para usar o conjunto de teste uma única vez: não usar o teste para selecionar atributos, ajustar hiperparâmetros ou escolher modelos; avaliá-lo apenas na etapa final.

## 7. Modelos e busca de hiperparâmetros

| Categoria obrigatória | Modelo escolhido | Espaço de busca / configuração |
|---|---|---|
| Linear | Regressão logística | `C` em {0,01; 0,1; 1; 10}; `class_weight` em {None, balanced}; StandardScaler no Pipeline; seleção pelo F1 da classe phishing |
| Árvore de decisão | Árvore de decisão (`DecisionTreeClassifier`) | `max_depth` em {3, 5, 7, 10, None}; `min_samples_leaf` em {1, 5, 10}; `class_weight` em {None, balanced}; sem escalonamento; seleção pelo F1 da classe phishing |
| Conjunto (floresta ou boosting) | A definir | A definir |
| Escolha livre | A definir | A definir |

A busca do modelo linear está registrada em `03_1_modelo_linear.ipynb` e a da árvore em `03_2_modelo_arvore.ipynb`; em ambos o critério foi o F1 da classe phishing, com recall e taxa de falsos positivos acompanhados. A busca dos demais modelos será registrada nas próximas etapas.

## 8. Resultados

### 8.1 Modelo linear (regressão logística)

Validação cruzada agrupada com cinco folds, usando apenas o conjunto de treino (8.843 observações) e os 30 atributos. A busca variou `C` em {0,01; 0,1; 1; 10} e `class_weight` em {None, balanced}; o melhor ajuste pelo F1 da classe phishing foi `C=0,01` com `class_weight=balanced`.

| Métrica | Média | Desvio-padrão |
|---|---|---|
| Recall (phishing) | 0,912 | 0,010 |
| Taxa de falsos positivos | 0,060 | 0,010 |
| Precisão (phishing) | 0,924 | 0,012 |
| F1 (phishing) | 0,918 | 0,009 |
| ROC AUC | 0,977 | 0,004 |
| Acurácia | 0,928 | 0,008 |

A configuração padrão (`C=1`, sem balanceamento) teve desempenho próximo: recall 0,904, taxa de falsos positivos 0,054 e F1 0,917. A busca, portanto, não trouxe ganho expressivo; o modelo linear já separa bem as classes com os 30 atributos. Os maiores coeficientes absolutos foram de `URL_of_Anchor` e `SSLfinal_State`, os mesmos atributos que já apareciam com maior associação na exploração; isso é uma indicação inicial, não uma seleção definitiva. O conjunto de teste não foi usado.

### 8.2 Árvore de decisão

Validação cruzada agrupada com cinco folds, usando apenas o conjunto de treino (8.843 observações) e os 30 atributos, sem escalonamento. A busca variou `max_depth` em {3, 5, 7, 10, None}, `min_samples_leaf` em {1, 5, 10} e `class_weight` em {None, balanced}; o melhor ajuste pelo F1 foi `max_depth=10`, `min_samples_leaf=1` e `class_weight=None`.

| Métrica | Média | Desvio-padrão |
|---|---|---|
| Recall (phishing) | 0,931 | 0,017 |
| Taxa de falsos positivos | 0,067 | 0,014 |
| Precisão (phishing) | 0,918 | 0,015 |
| F1 (phishing) | 0,924 | 0,011 |
| ROC AUC | 0,963 | 0,007 |
| Acurácia | 0,932 | 0,009 |

Três configurações empataram em F1 0,924; a busca escolheu a primeira, mas a alternativa com `max_depth=None` e `min_samples_leaf=10` teve FPR menor (0,053) e ROC AUC maior (0,973), com recall um pouco menor (0,916). A árvore padrão, sem limite de profundidade, teve recall 0,928, taxa de falsos positivos 0,079 e F1 0,916; limitar a profundidade reduziu os falsos positivos e melhorou o F1. Em comparação com o modelo linear, a árvore teve recall e F1 um pouco maiores (0,931 e 0,924 contra 0,912 e 0,918), mas taxa de falsos positivos maior (0,067 contra 0,060) e ROC AUC menor (0,963 contra 0,977). As maiores importâncias foram de `SSLfinal_State` (0,678) e `URL_of_Anchor` (0,114). O conjunto de teste não foi usado.

<!-- Inserir, ao final, a avaliação única no teste e os resultados dos demais modelos. -->

## 9. Discussão e limitações

## 10. Conclusão

## 11. Reprodutibilidade

<!-- Versões de bibliotecas, instruções e ordem dos notebooks. -->

## Referências

- UCI Machine Learning Repository. [Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing).
