# Task: Exploratory Data Analysis

```yaml
task_name: "Run Exploratory Analysis"
status: pending
responsible_executor: data-analyst
execution_type: Agent
estimated_time: "1-3h"
quality_gate: analysis-quality-checklist
pattern: AN-TP-001
input:
  - "Dataset processado (score ≥ 70)"
  - "Pergunta de negócio"
output:
  - "Relatório de EDA (distribuições, correlações, segmentos)"
  - "Hipóteses testáveis"
  - "Resultados de testes/modelos com incerteza"
dependencies: ["build-pipeline"]
```

## Action Items
1. Univariada: distribuição de cada variável-chave (não só média).
2. Bivariada/multivariada: correlações, cruzamentos, segmentação.
3. Levantar **hipóteses H0/H1** ligadas à pergunta de negócio.
4. Escolher e aplicar o teste adequado (t-test, qui-quadrado, ANOVA…).
5. Reportar **tamanho de efeito + p-valor**, não só significância.
6. (Opcional) Modelo básico com **baseline** e métricas (AUC, RMSE…).
7. Declarar **limitações** (amostra, período, viés, confundidores).

## Acceptance Criteria
- [ ] Distribuições inspecionadas antes de médias.
- [ ] Cada achado tem incerteza declarada.
- [ ] Causalidade não afirmada a partir de correlação.
- [ ] Limitações explícitas.

## Handoff
- `viz-specialist *dashboard` (visualizar) e `insights-strategist *report` (interpretar).
