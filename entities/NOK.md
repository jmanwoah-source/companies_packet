---
ticker: NOK
name: "Nokia Oyj"
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -14.01
quant_composite_score: 43.0
market_cap: 42272249074.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 24.41
s5_sv_pct: 54.5
s5_dtc: 1.6
s5_pc_vol: 0.199
s5_em_5d_pct: 7.63
s5_div: -0.06
s5_wc_mat: null
s5_updated: "2026-12-15"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: abcce741f22adba6cc34f514ec1968ded3bff71c70d32d108f43fc65d958a3b6
---

# Nokia Oyj (NOK)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -14.01 / 43.00 |
| Market Cap | $42.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 7.47 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.435 / 0.555 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 11.32% / 25844.0 |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-28 (days: 44, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (0.80%)

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[CIEN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 24.41 | 54.5% | 1.6 | 0.1989 | 7.63% | -0.06 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $13.91 was 85% above NOK's recorded price of $7.49 (12 analysts)
- **[medium] `short_interest_spike`:** Short interest in NOK rose 23% to 103.59M shares (~1.6 days to cover)
- **[medium] `price_sentiment_divergence`:** NOK price down 5.6% with significantly lower volume (0 vs 61.04M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
