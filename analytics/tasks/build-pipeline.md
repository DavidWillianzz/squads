# Task: Build Cleaning Pipeline

```yaml
task_name: "Build Cleaning Pipeline"
status: pending
responsible_executor: data-engineer
execution_type: Agent
estimated_time: "1-2h"
quality_gate: data-quality-gate
pattern: AN-TP-001
input:
  - "Dataset bruto + relatório de profiling"
output:
  - "Pipeline reprodutível (sequência de passos versionada)"
  - "Dataset processado"
  - "Log de transformações + score before/after"
dependencies: ["profile-dataset"]
```

## Action Items
1. Definir a ordem dos passos: load → dropduplicates → cast_types → impute → clip_outliers → normalize → export.
2. Para cada coluna problemática, escolher e **registrar** a regra (ex.: imputar mediana, drop, default).
3. Tratar duplicatas com chave explícita.
4. Padronizar categorias (trim, lower, mapeamento de sinônimos).
5. Garantir **idempotência**: rodar do zero reproduz o mesmo resultado.
6. Exportar dataset processado + documentar o schema final.
7. Recalcular o score (before/after).

## Acceptance Criteria
- [ ] Cada transformação está registrada com motivo.
- [ ] Pipeline roda do zero sem intervenção manual.
- [ ] Score after ≥ 70.
- [ ] Schema final documentado.

## Handoff
- `data-analyst *eda` com o dataset processado.
