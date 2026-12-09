---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -15.61
quant_composite_score: 42.19
market_cap: 7070107928.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.15
s5_sv_pct: 42.11
s5_dtc: 4.79
s5_pc_vol: 0.501
s5_em_5d_pct: 9.42
s5_div: 0.312
s5_wc_mat: null
s5_updated: "2026-12-09"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
wiki_state_hash: b7a6769b1879ef6c1d60617dcddc6ab47a38116ed2d941618cf0cd1161dad38e
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -15.61 / 42.19 |
| Market Cap | $7.07B (Sweet Spot $2B-$80B: Yes) |
| Price | 39.66 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.458 / 0.592 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6943 / 0.6528 / 1.064 |
| Primary 0.45d Spread / OI / DTE | 5.13% / 9513 / 37 |
| 25d Skew Norm / 5d Delta | 0.0331 / 0.1467 |
| 25d Call Wing (Spread / OI) | 13.82% / 6318.0 |
| 25d Put Wing (Spread / OI) | 21.45% / 6478.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: REMX (7.69%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 6151 chars / No |
| Primary Risk | Fortress balance sheet ($1.8B cash), major strategic floor (DoW/Apple), and high AltmanZ (3.13) strongly contradict bearish thesis. |
| Tribunal Summary | MP Materials is a strategic national asset with fortress liquidity ($1.8B) and secured demand (DoW/Apple). The PUT thesis is severely undermined by the lack of financial distress and presence of government-backed revenue floors, creating a high risk of a squeeze or fundamental rebound. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.15 | 42.11% | 4.79 | 0.5006 | 9.42% | 0.3121 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $64.50 was 76% above MP's recorded price of $36.45 (16 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on MP surged to 38% of volume, well above its 20-day avg of 22%
- **[medium] `price_sentiment_divergence`:** MP price down 2.9% with lower than average volume (4.83M vs 6.66M average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
