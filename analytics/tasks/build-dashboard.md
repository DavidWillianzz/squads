# Task: Build Dashboard

```yaml
task_name: "Build Dashboard"
status: pending
responsible_executor: viz-specialist
execution_type: Agent
estimated_time: "1-2h"
pattern: AN-TP-001
input:
  - "Achados da EDA + métricas-chave"
  - "Público-alvo do dashboard"
output:
  - "Layout do dashboard (painéis + hierarquia)"
  - "Spec de cada gráfico (tipo, encoding, eixos, cor)"
dependencies: ["exploratory-analysis"]
```

## Action Items
1. Identificar a pergunta de cada painel (comparação, tendência, distribuição, relação).
2. Mapear o tipo de dado de cada variável (categórico/temporal/quantitativo).
3. Escolher o gráfico correto e **justificar** o encoding.
4. Garantir honestidade: eixo no zero quando relevante, sem 3D, cor funcional.
5. Definir hierarquia de leitura (KPI topo → drivers → detalhe).
6. Uma mensagem por painel.

## Acceptance Criteria
- [ ] Cada gráfico justificado pela pergunta + tipo de dado.
- [ ] Sem distorção visual (eixos honestos).
- [ ] Mensagem do painel legível em ~5s.

## Handoff
- `insights-strategist *report` para embutir visuais na narrativa.
