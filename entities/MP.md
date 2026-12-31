---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -45.95
quant_composite_score: 27.02
market_cap: 7408817083.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -15.43
s5_sv_pct: 47.41
s5_dtc: 5.36
s5_pc_vol: 0.481
s5_em_5d_pct: 10.58
s5_div: 0.095
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/tight
wiki_state_hash: 463144e1a4950392072419e11c692f7b5eb7d21252da048414c53fdbae5895f2
---

# MP Materials Corp. (MP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -45.95 / 27.02 |
| Market Cap | $7.41B (Sweet Spot $2B-$80B: Yes) |
| Price | 41.56 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / THIN_SHORT_WING |
| Bull / Bear Edge | 0.310 / 0.732 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7229 / 0.7555 / 0.957 |
| Primary 0.45d Spread / OI / DTE | 7.30% / 2324 / 50 |
| 25d Skew Norm / 5d Delta | -0.0907 / N/A |
| 25d Call Wing (Spread / OI) | 15.62% / 1037.0 |
| 25d Put Wing (Spread / OI) | 20.85% / 3633.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -15.43 | 47.41% | 5.36 | 0.4813 | 10.58% | 0.0954 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $62.94 was 49% above MP's recorded price of $42.05 (16 analysts)
- **[medium] `volume_spike_anomaly`:** MP shows unusual volume spike: 30.78M vs 15.08M average (2.0x normal), indicating increased interest or potential news catalyst
- **[medium] `sentiment_price_divergence`:** MP sentiment reads bearish (-0.15) while the share price rose 3.7% on Dec 24
<!-- STAGE5_END -->
