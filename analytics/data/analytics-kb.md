# Analytics Knowledge Base

Knowledge base compartilhada pelo squad analytics.

## Ciclo de referência (CRISP-DM adaptado)
1. Business Understanding — qual decisão? (analytics-chief)
2. Data Understanding — profiling/qualidade (data-engineer)
3. Data Preparation — limpeza/pipeline (data-engineer)
4. Modeling/Analysis — EDA, testes, modelo (data-analyst)
5. Visualization — dashboards (viz-specialist)
6. Insight/Deployment — recomendações (insights-strategist)

## Dimensões de qualidade de dados
- Completeness, Validity, Consistency, Accuracy, Timeliness, Interpretability.

## Escolha de gráfico (resumo)
| Pergunta | Gráfico recomendado |
|----------|---------------------|
| Comparação entre categorias | barra (ordenada) |
| Tendência no tempo | linha |
| Distribuição | histograma / boxplot |
| Relação entre 2 quantitativas | dispersão |
| Composição | barra empilhada (evitar pizza > 4 fatias) |

## Testes estatísticos (resumo)
| Situação | Teste |
|----------|-------|
| Média de 2 grupos | t-test |
| Médias de 3+ grupos | ANOVA |
| Associação entre categóricas | qui-quadrado |
| Relação linear | correlação de Pearson/Spearman |

## Princípios
- Correlação não é causalidade.
- Olhar a distribuição antes da média.
- Todo insight precisa responder "e daí?".
- Sem proveniência, não há conclusão.
