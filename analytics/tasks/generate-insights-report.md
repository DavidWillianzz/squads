# Task: Generate Insights Report

```yaml
task_name: "Generate Insights Report"
status: pending
responsible_executor: insights-strategist
execution_type: Hybrid
estimated_time: "1-2h"
quality_gate: analysis-quality-checklist
pattern: AN-TP-001
input:
  - "Achados da EDA + visuais do dashboard"
  - "Pergunta/decisão de negócio"
output:
  - "Relatório de insights (template insights-report-tmpl)"
  - "KPIs e recomendações priorizadas"
dependencies: ["exploratory-analysis", "build-dashboard"]
```

## Action Items
1. Para cada achado, aplicar **Finding → So-What → Action**.
2. Escrever em pirâmide: conclusão primeiro, evidência depois.
3. Quantificar o impacto no negócio (R$, %, risco).
4. Definir KPI norte + drivers ligados à decisão.
5. Priorizar recomendações por **impacto × esforço**.
6. Carregar as **limitações** do analista para dentro das recomendações.

## Acceptance Criteria
- [ ] Cada insight tem ação acionável.
- [ ] Evidência rastreável até o dado.
- [ ] Incerteza preservada (sem assertividade falsa).
- [ ] Recomendações priorizadas.

## Handoff
- `analytics-chief` para consolidação e entrega final (com before/after de qualidade).
