---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -47.31
quant_composite_score: 26.34
market_cap: 7408817083.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 1.04
s5_sv_pct: 63.44
s5_dtc: 5.36
s5_pc_vol: 0.434
s5_em_5d_pct: 9.62
s5_div: 0.032
s5_wc_mat: 0.0
s5_updated: "2026-12-28"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
wiki_state_hash: 9574623291c8418e3e8d44d1b712ccafdc8b77eec92a67e558054482b1c3b774
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -47.31 / 26.34 |
| Market Cap | $7.41B (Sweet Spot $2B-$80B: Yes) |
| Price | 41.56 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.324 / 0.761 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7471 / 0.7791 / 0.959 |
| Primary 0.45d Spread / OI / DTE | 2.70% / 1902 / 53 |
| 25d Skew Norm / 5d Delta | -0.1227 / -0.0902 |
| 25d Call Wing (Spread / OI) | 13.33% / 806.0 |
| 25d Put Wing (Spread / OI) | 9.66% / 3431.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 59, tag: CLEAN_WINDOW)
- Constituent ETFs: REMX (5.76%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -8.0 |
| 10-K Corpus / Degraded | 6151 chars / No |
| Primary Risk | Fortress balance sheet ($1.8B cash), major strategic floor (DoW/Apple), and high AltmanZ (3.13) strongly contradict bearish thesis. |
| Tribunal Summary | MP Materials is a strategic national asset with fortress liquidity ($1.8B) and secured demand (DoW/Apple). The PUT thesis is severely undermined by the lack of financial distress and presence of government-backed revenue floors, creating a high risk of a squeeze or fundamental rebound. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 1.04 | 63.44% | 5.36 | 0.4339 | 9.62% | 0.0318 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $62.94 was 51% above MP's recorded price of $41.56 (16 analysts)
- **[medium] `sentiment_price_divergence`:** MP sentiment reads bearish (-0.15) while the share price rose 3.7% on Dec 24
- **[high] `mention_anomaly`:** MP experiencing extreme mention volume spike: 86 mentions (4.2σ above its recent baseline)
<!-- STAGE5_END -->
