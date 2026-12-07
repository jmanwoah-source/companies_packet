---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -23.16
quant_composite_score: 38.42
market_cap: 6012143490.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.0
s5_sv_pct: 47.03
s5_dtc: 1.38
s5_pc_vol: 0.373
s5_em_5d_pct: 12.23
s5_div: 0.164
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 30ce80c46bd26d32dd3d7f340ac53b4f34f7418d928140956c667a18ab84670e
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -23.16 / 38.42 |
| Market Cap | $6.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.90 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.517 / 0.718 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8961 / 1.3578 / 0.660 |
| Primary 0.45d Spread / OI / DTE | 30.77% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.1032 / 0.0532 |
| 25d Call Wing (Spread / OI) | 78.79% / 4.0 |
| 25d Put Wing (Spread / OI) | 48.89% / 0.0 |
| Risk Note |  | convexity_gate: spread 30.8%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.62%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T01:29Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 75% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The combination of 31.88% YoY share count dilution and a -100% QoQ deferred revenue delta signals a severe liquidity or accounting anomaly that undermines the sustainability of the reported 89% revenue growth. |
| Tribunal Summary | The long thesis relies on a narrative of AI-driven demand, but the financial signals reveal a company in distress. A 31.88% year-over-year increase in share count is a massive dilution event that erodes equity value, while the -100% quarter-over-quarter change in deferred revenue suggests a complete collapse in future revenue visibility or a significant accounting restatement. Although backlog grew 256%, the lack of evidence for inventory management combined with the extreme dilution and revenue recognition red flags creates a high probability of structural failure. The 'fortress' financial me |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HUBB]], [[NVT]], [[VRT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 47.03% | 1.38 | 0.3734 | 12.23% | 0.1638 | None |

### PRO Anomalies
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on FPS surged to 27% of volume, well above its 20-day avg of 14%
- **[medium] `short_interest_spike`:** Short interest in FPS rose 27% to 17.52M shares (9.2% of float, ~1.4 days to cover)
- **[medium] `sentiment_price_divergence`:** FPS sentiment reads bullish (0.71) while the share price fell 4.8% on Dec 6
<!-- STAGE5_END -->
