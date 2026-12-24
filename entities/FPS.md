---
ticker: FPS
name: "Forgent Power Solutions, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: 12.17
quant_composite_score: 56.08
market_cap: 6742385576.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 2.67
s5_sv_pct: 29.75
s5_dtc: 2.01
s5_pc_vol: 0.909
s5_em_5d_pct: 10.17
s5_div: 0.17
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/energy_materials
- etf/grid
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/retail_crowded
- signal/sympathy_lag
wiki_state_hash: e32d144f2154ef0f3e099b52a39a237d061d81c6b68f44a35ca3db18e9f0abd4
---

# Forgent Power Solutions, Inc. (FPS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 12.17 / 56.08 |
| Market Cap | $6.74B (Sweet Spot $2B-$80B: Yes) |
| Price | 24.56 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.625 / 0.522 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8022 / 0.8968 / 0.894 |
| Primary 0.45d Spread / OI / DTE | 9.90% / 2961 / 57 |
| 25d Skew Norm / 5d Delta | 0.0620 / -0.0837 |
| 25d Call Wing (Spread / OI) | 17.39% / 2173.0 |
| 25d Put Wing (Spread / OI) | 32.73% / 954.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-15 (days: 53, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.63%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T01:29Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 75% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Primary Risk | The combination of 31.88% YoY share count dilution and a -100% QoQ deferred revenue delta signals a severe liquidity or accounting anomaly that undermines the sustainability of the reported 89% revenue growth. |
| Tribunal Summary | The long thesis relies on a narrative of AI-driven demand, but the financial signals reveal a company in distress. A 31.88% year-over-year increase in share count is a massive dilution event that erodes equity value, while the -100% quarter-over-quarter change in deferred revenue suggests a complete collapse in future revenue visibility or a significant accounting restatement. Although backlog grew 256%, the lack of evidence for inventory management combined with the extreme dilution and revenue recognition red flags creates a high probability of structural failure. The 'fortress' financial me |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[HUBB]], [[NVT]], [[VRT]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 2.67 | 29.75% | 2.01 | 0.9092 | 10.17% | 0.1699 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[VRT]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.00 was 57% above FPS's recorded price of $24.08 (13 analysts)
- **[medium] `price_sentiment_divergence`:** FPS price up 2.2% with lower than average volume (4.82M vs 6.71M average, 0.7x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** FPS price down 7.8% with significantly lower volume (0 vs 6.77M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
