---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 31.59
quant_composite_score: 65.79
market_cap: 6506292270.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 10.09
s5_sv_pct: 26.29
s5_dtc: 2.14
s5_pc_vol: 0.534
s5_em_5d_pct: 10.52
s5_div: 0.578
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: 02571832d32516ae913c3dbf6772a64037c764e6b854f6e2e0f859e6c221f331
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 31.59 / 65.79 |
| Market Cap | $6.51B (Sweet Spot $2B-$80B: Yes) |
| Price | 23.70 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.622 / 0.344 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.8517 / 0.8136 / 1.047 |
| Primary 0.45d Spread / OI / DTE | 13.04% / 750 / 50 |
| 25d Skew Norm / 5d Delta | 0.0700 / N/A |
| 25d Call Wing (Spread / OI) | 37.84% / 435.0 |
| 25d Put Wing (Spread / OI) | 24.39% / 1773.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-15 (days: 46, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.65%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T01:29Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 75% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The combination of 31.88% YoY share count dilution and a -100% QoQ deferred revenue delta signals a severe liquidity or accounting anomaly that undermines the sustainability of the reported 89% revenue growth. |
| Tribunal Summary | The long thesis relies on a narrative of AI-driven demand, but the financial signals reveal a company in distress. A 31.88% year-over-year increase in share count is a massive dilution event that erodes equity value, while the -100% quarter-over-quarter change in deferred revenue suggests a complete collapse in future revenue visibility or a significant accounting restatement. Although backlog grew 256%, the lack of evidence for inventory management combined with the extreme dilution and revenue recognition red flags creates a high probability of structural failure. The 'fortress' financial me |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[HUBB]], [[NVT]], [[VRT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 10.09 | 26.29% | 2.14 | 0.5341 | 10.52% | 0.578 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.00 was 72% above FPS's recorded price of $21.98 (13 analysts)
- **[medium] `sentiment_price_divergence`:** FPS sentiment reads bullish (1.00) while the share price fell 3.8% on Dec 30
- **[medium] `price_sentiment_divergence`:** FPS price down 3.8% with significantly lower volume (0 vs 5.96M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
