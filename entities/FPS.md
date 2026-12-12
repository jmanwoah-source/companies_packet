---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 14.83
quant_composite_score: 57.41
market_cap: 5806248165.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 15.7
s5_sv_pct: 45.08
s5_dtc: 2.01
s5_pc_vol: 0.284
s5_em_5d_pct: 12.44
s5_div: 0.336
s5_wc_mat: null
s5_updated: "2026-12-11"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 3dc458b155e6b3e7d928a39b6e45216c8fb8cf1922029093fb25901f43415571
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 14.83 / 57.41 |
| Market Cap | $5.81B (Sweet Spot $2B-$80B: Yes) |
| Price | 21.15 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.616 / 0.489 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8783 / 1.2012 / 0.731 |
| Primary 0.45d Spread / OI / DTE | 14.08% / 486 / 35 |
| 25d Skew Norm / 5d Delta | 0.1205 / 0.0173 |
| 25d Call Wing (Spread / OI) | 66.67% / 595.0 |
| 25d Put Wing (Spread / OI) | 23.53% / 380.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: GRID (0.58%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T01:29Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 75% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The combination of 31.88% YoY share count dilution and a -100% QoQ deferred revenue delta signals a severe liquidity or accounting anomaly that undermines the sustainability of the reported 89% revenue growth. |
| Tribunal Summary | The long thesis relies on a narrative of AI-driven demand, but the financial signals reveal a company in distress. A 31.88% year-over-year increase in share count is a massive dilution event that erodes equity value, while the -100% quarter-over-quarter change in deferred revenue suggests a complete collapse in future revenue visibility or a significant accounting restatement. Although backlog grew 256%, the lack of evidence for inventory management combined with the extreme dilution and revenue recognition red flags creates a high probability of structural failure. The 'fortress' financial me |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-11)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[HUBB]], [[NVT]], [[VRT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.7 | 45.08% | 2.01 | 0.2839 | 12.44% | 0.3359 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.77 was 84% above FPS's recorded price of $21.04 (13 analysts)
- **[medium] `price_sentiment_divergence`:** FPS price down 6.7% with significantly lower volume (0 vs 8.70M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** FPS sentiment reads bullish (0.50) while the share price fell 6.7% on Dec 9
<!-- STAGE5_END -->
