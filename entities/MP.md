---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -43.89
quant_composite_score: 28.06
market_cap: 6258988637.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.54
s5_sv_pct: 43.53
s5_dtc: 5.5
s5_pc_vol: 0.23
s5_em_5d_pct: 9.62
s5_div: 0.125
s5_wc_mat: 0.0
s5_updated: "2026-12-18"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- action/veto_squeeze
- signal/squeeze_veto
- signal/retail_crowded
wiki_state_hash: 8f2b5ad101d93a7601827d85efe035b2ad6a26702e21278e36c2931d1d30c01b
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -43.89 / 28.06 |
| Market Cap | $6.26B (Sweet Spot $2B-$80B: Yes) |
| Price | 35.11 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.344 / 0.744 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6576 / 0.6935 / 0.948 |
| Primary 0.45d Spread / OI / DTE | 9.77% / 498 / 60 |
| 25d Skew Norm / 5d Delta | -0.0265 / -0.0440 |
| 25d Call Wing (Spread / OI) | 44.90% / 103.0 |
| 25d Put Wing (Spread / OI) | 31.22% / 130.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (6.48%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 6151 chars / No |
| Primary Risk | Fortress balance sheet ($1.8B cash), major strategic floor (DoW/Apple), and high AltmanZ (3.13) strongly contradict bearish thesis. |
| Tribunal Summary | MP Materials is a strategic national asset with fortress liquidity ($1.8B) and secured demand (DoW/Apple). The PUT thesis is severely undermined by the lack of financial distress and presence of government-backed revenue floors, creating a high risk of a squeeze or fundamental rebound. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.54 | 43.53% | 5.5 | 0.2302 | 9.62% | 0.1251 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $62.94 was 89% above MP's recorded price of $33.20 (16 analysts)
- **[medium] `price_sentiment_divergence`:** MP price up 2.1% with significantly lower volume (0 vs 6.80M average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** MP price down 2.4% with significantly lower volume (0 vs 6.62M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
