---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -53.66
quant_composite_score: 23.17
market_cap: 7408817083.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.08
s5_sv_pct: 63.44
s5_dtc: 5.36
s5_pc_vol: 0.434
s5_em_5d_pct: 9.62
s5_div: 0.075
s5_wc_mat: 0.0
s5_updated: "2026-12-25"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: c01c2a74166619e4db2525a3b378d42130bfc8929495dfb9939ab3a761e416da
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -53.66 / 23.17 |
| Market Cap | $7.41B (Sweet Spot $2B-$80B: Yes) |
| Price | 41.56 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.377 / 0.886 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6886 / 0.7766 / 0.887 |
| Primary 0.45d Spread / OI / DTE | 7.63% / 1786 / 57 |
| 25d Skew Norm / 5d Delta | -0.0578 / -0.2350 |
| 25d Call Wing (Spread / OI) | 6.19% / 2060.0 |
| 25d Put Wing (Spread / OI) | 21.91% / 422.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.08 | 63.44% | 5.36 | 0.4339 | 9.62% | 0.0746 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $62.94 was 51% above MP's recorded price of $41.56 (16 analysts)
- **[medium] `sentiment_price_divergence`:** MP sentiment reads bearish (-0.15) while the share price rose 3.7% on Dec 24
- **[high] `mention_anomaly`:** MP experiencing extreme mention volume spike: 86 mentions (4.2σ above its recent baseline)
<!-- STAGE5_END -->
