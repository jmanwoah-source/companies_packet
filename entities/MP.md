---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -31.7
quant_composite_score: 34.15
market_cap: 6280380794.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -1.53
s5_sv_pct: 56.45
s5_dtc: 5.5
s5_pc_vol: 0.445
s5_em_5d_pct: 9.76
s5_div: 0.095
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
wiki_state_hash: 97078509e4c8a90da025e86150824bdb3b4d44a0b2c8ae990be0e0e78f54516c
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -31.70 / 34.15 |
| Market Cap | $6.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 35.23 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.370 / 0.649 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7054 / 0.7156 / 0.986 |
| Primary 0.45d Spread / OI / DTE | 4.98% / 3443 / 31 |
| 25d Skew Norm / 5d Delta | -0.0011 / 0.0070 |
| 25d Call Wing (Spread / OI) | 9.27% / 9214.0 |
| 25d Put Wing (Spread / OI) | 5.58% / 3400.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -1.53 | 56.45% | 5.5 | 0.4447 | 9.76% | 0.095 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $62.94 was 85% above MP's recorded price of $34.00 (16 analysts)
- **[medium] `sentiment_price_divergence`:** MP sentiment reads bullish (0.33) while the share price fell 3.5% on Dec 14
- **[medium] `price_sentiment_divergence`:** MP price down 3.5% with significantly lower volume (0 vs 6.57M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
