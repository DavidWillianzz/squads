# Quality Gate: Data Quality (0-100)

**Pattern:** AN-QG-001 · **Política:** always_active · **Threshold:** ≥ 70 para liberar análise.

## Pontuação por categoria (ver config.yaml)

| Categoria | Peso | O que verificar | Aprovado se |
|-----------|------|-----------------|-------------|
| Completeness | 25 | null rate, cobertura, linhas vazias | null rate < 5% nas colunas-chave |
| Validity | 20 | tipos, formatos, ranges | 0 violações críticas de tipo/range |
| Consistency | 15 | duplicatas, integridade, padronização | 0 duplicatas em chave; categorias padronizadas |
| Accuracy | 15 | outliers, plausibilidade | outliers investigados, não ignorados |
| Timeliness | 10 | frescor, gaps temporais | sem gaps que invalidem a janela |
| Interpretability | 15 | clareza de métricas, doc | métricas documentadas |

## Regra de decisão
- **Score ≥ 90** → 🟢 liberar (OPERATIONAL).
- **70 ≤ Score < 90** → 🟡 liberar com ressalvas registradas.
- **Score < 70** → 🔴 FAIL: voltar ao `data-engineer *pipeline`.

## Veto (bloqueia independente do score)
- [ ] Chave primária com duplicatas.
- [ ] Coluna-alvo da análise com null rate > 30%.
- [ ] Datas/valores fisicamente impossíveis não tratados.

## Saída
`PASS|FAIL` + score total + score por categoria + lista de ressalvas/vetos.
