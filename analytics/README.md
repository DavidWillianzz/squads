# Data & Analytics Squad 📊

> Squad AIOX para transformar dados brutos em decisões: profiling, pipelines, EDA, modelagem, dashboards e relatórios de insights.

**Pattern:** SC-DP-003 (Squad README) · **Maturidade:** 🟡 DEVELOPING (score 7.5)

---

## Visão Geral

O **Data & Analytics Squad** é um departamento de dados completo. Ele recebe um
dataset bruto, mede a qualidade (score 0-100), limpa e estrutura, executa análise
exploratória, modela estatística/ML básico, constrói dashboards e entrega um
relatório de insights acionáveis — sempre mostrando o *before/after* da qualidade.

### Propósito

Reduzir o caminho entre "tenho um CSV" e "sei o que fazer com ele", com cadeia de
comando clara e quality gates determinísticos.

### Domínio

Dados & Analytics — ETL, data quality, EDA, estatística, visualização e data storytelling.

---

## Agents

| Agent | Ícone | Tier | Papel | Comandos Principais |
|-------|-------|------|-------|---------------------|
| @analytics-chief | 📊 | 0 | Orquestrador: diagnostica e roteia | `*route`, `*full-cycle`, `*status` |
| @data-engineer | 🛠️ | 1 | Profiling, limpeza e pipelines | `*profile`, `*pipeline`, `*quality-gate` |
| @data-analyst | 🔎 | 1 | Análise exploratória e modelagem | `*eda`, `*model`, `*hypothesis` |
| @insights-strategist | 🧭 | 1 | Insights e storytelling de dados | `*report`, `*kpis`, `*recommend` |
| @viz-specialist | 🎨 | 2 | Visualização e dashboards | `*dashboard`, `*chart` |

---

## Estrutura

```
squads/analytics/
├── config.yaml             # Configuração do squad (tiers, scoring, patterns)
├── README.md
├── agents/                 # Definições de agents (hybrid loader)
│   ├── analytics-chief.md
│   ├── data-engineer.md
│   ├── data-analyst.md
│   ├── insights-strategist.md
│   └── viz-specialist.md
├── tasks/                  # Tasks executáveis (anatomia AN-TP-001)
│   ├── profile-dataset.md
│   ├── build-pipeline.md
│   ├── exploratory-analysis.md
│   ├── build-dashboard.md
│   └── generate-insights-report.md
├── checklists/             # Quality gates
│   ├── data-quality-gate.md
│   └── analysis-quality-checklist.md
├── workflows/              # Orquestrações
│   └── wf-analytics-full-cycle.yaml
├── data/                   # Knowledge base
│   └── analytics-kb.md
└── templates/              # Templates reutilizáveis
    └── insights-report-tmpl.md
```

---

## Quickstart

```bash
# 1. Ative o chief
@analytics-chief

# 2. Veja os comandos
*help

# 3. Rode o ciclo completo sobre um dataset
*full-cycle data/raw/vendas.csv

# ou passo a passo:
*profile data/raw/vendas.csv      # data-engineer
*eda                               # data-analyst
*dashboard                         # viz-specialist
*report                            # insights-strategist
```

---

## Sistema de Tiers

```
Tier 0 — analytics-chief        → classifica intenção, roteia, valida quality gate
  ├── Tier 1 — data-engineer    → profiling, limpeza, pipeline
  ├── Tier 1 — data-analyst     → EDA, hipóteses, modelagem
  ├── Tier 1 — insights-strategist → KPIs, relatório, recomendações
  └── Tier 2 — viz-specialist   → dashboards e gráficos
```

## Data Quality Score (0-100)

| Categoria | Peso | Responsável |
|-----------|------|-------------|
| Completeness | 25 | data-engineer |
| Validity | 20 | data-engineer |
| Consistency | 15 | data-engineer |
| Accuracy | 15 | data-analyst |
| Timeliness | 10 | data-engineer |
| Interpretability | 15 | insights-strategist |

Gate mínimo para liberar análise: **score ≥ 70**.

---

## Instalação manual

```bash
git clone https://github.com/SynkraAI/aiox-squads.git
cp -r squads/analytics ./squads/analytics   # dentro de um projeto AIOX
@analytics-chief
```

---

Criado com o workflow `@squad-creator *create-squad analytics` (padrão AIOX). Licença MIT.
