# Task: Profile Dataset

```yaml
task_name: "Profile Dataset"
status: pending
responsible_executor: data-engineer
execution_type: Agent
estimated_time: "0.5-1h"
quality_gate: data-quality-gate
pattern: AN-TP-001
input:
  - "Caminho do dataset bruto (csv/parquet/xlsx)"
  - "Dicionário de dados (opcional)"
output:
  - "Relatório de profiling"
  - "Score de qualidade 0-100 por categoria"
  - "Lista de problemas priorizados"
dependencies: []
```

## Action Items
1. Carregar o dataset e inferir o schema (tipos, nº de linhas/colunas).
2. Calcular **completeness**: null rate por coluna, linhas vazias, cobertura.
3. Calcular **validity**: tipos corretos, formatos (datas, emails), ranges válidos.
4. Calcular **consistency**: duplicatas, integridade referencial, padronização de categorias.
5. Detectar **outliers** (IQR/z-score) e marcar para investigação (não remover).
6. Avaliar **timeliness**: frescor e gaps temporais (se houver coluna de data).
7. Consolidar o **score 0-100** ponderado (ver config.yaml `scoring_system`).
8. Priorizar problemas por impacto na análise downstream.

## Acceptance Criteria
- [ ] Score calculado por todas as categorias do `scoring_system`.
- [ ] Cada problema tem coluna, severidade e ação sugerida.
- [ ] Nenhum dado foi alterado nesta task (só medição).
- [ ] Recomendação clara: liberar (≥70) ou limpar antes.

## Handoff
- Score ≥ 70 → `data-analyst *eda`.
- Score < 70 → `data-engineer *pipeline` (limpeza).
