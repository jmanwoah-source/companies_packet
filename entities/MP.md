---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -27.14
quant_composite_score: 36.43
market_cap: 6280380794.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -10.44
s5_sv_pct: 46.82
s5_dtc: 5.5
s5_pc_vol: 0.562
s5_em_5d_pct: 9.01
s5_div: 0.096
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
wiki_state_hash: 02d8db64524cf428b0292ab054fa34c1e06f4e9393b6951f15a80b3278096e61
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -27.14 / 36.43 |
| Market Cap | $6.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 35.23 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.413 / 0.649 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7171 / 0.7211 / 0.994 |
| Primary 0.45d Spread / OI / DTE | 12.15% / 3248 / 32 |
| 25d Skew Norm / 5d Delta | -0.0788 / -0.1119 |
| 25d Call Wing (Spread / OI) | 48.76% / 9153.0 |
| 25d Put Wing (Spread / OI) | 42.11% / 4170.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (7.33%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 6151 chars / No |
| Primary Risk | Fortress balance sheet ($1.8B cash), major strategic floor (DoW/Apple), and high AltmanZ (3.13) strongly contradict bearish thesis. |
| Tribunal Summary | MP Materials is a strategic national asset with fortress liquidity ($1.8B) and secured demand (DoW/Apple). The PUT thesis is severely undermined by the lack of financial distress and presence of government-backed revenue floors, creating a high risk of a squeeze or fundamental rebound. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -10.44 | 46.82% | 5.5 | 0.5617 | 9.01% | 0.0957 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $62.94 was 78% above MP's recorded price of $35.23 (16 analysts)
- **[medium] `price_sentiment_divergence`:** MP price down 6.3% with significantly lower volume (0 vs 6.82M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** MP sentiment reads bullish (0.30) while the share price fell 5.4% on Dec 9
<!-- STAGE5_END -->
