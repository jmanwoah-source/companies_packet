---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: GOLDEN
net_score: 76.22
quant_composite_score: 88.11
market_cap: 16076501100.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.73
s5_sv_pct: 53.84
s5_dtc: 2.64
s5_pc_vol: 0.327
s5_em_5d_pct: 5.43
s5_div: -0.143
s5_wc_mat: 0.0
s5_updated: "2026-12-02"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/golden
- gate/note_convexity
wiki_state_hash: 4d976c2fc394e72bd6a24ad92b1a80ed272aeb7687c7d5e5e5e76b2e676a300b
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 76.22 / 88.11 |
| Market Cap | $16.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 131.78 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.877 / 0.026 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (2.68%), JEDI (1.34%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-02 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 13984 chars / No |
| Primary Risk | FCF down 30% YoY signals margin pressure; VA contract outcome is binary risk with draft RFP uncertainty. |
| Tribunal Summary | Strong book-to-bill (1.2x) and fortress balance sheet (AltmanZ 3.15) support the call thesis. However, the 30% FCF decline and pending VA contract RFP introduce margin and binary execution risks that temper the bullish conviction for a 30-60 DTE horizon. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-02)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.73 | 53.84% | 2.64 | 0.3269 | 5.43% | -0.1433 | 0.0 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** LDOS sentiment reads bullish (0.88) while the share price fell 0.8% on Dec 1
- **[medium] `volume_drop_anomaly`:** LDOS shows unusual volume drop: 399.72K vs 901.91K average (0.4x normal), indicating decreased interest or consolidation phase
- **[high] `company_kpi_trend`:** LDOS: Free Cash Flow down 30.0% year over year, Q3 2025 to Q3 2026 (unfavorable)
<!-- STAGE5_END -->
