---
ticker: MP
name: "MP Materials Corp."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -43.89
quant_composite_score: 28.06
market_cap: 6258988637.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 29.14
s5_sv_pct: 61.92
s5_dtc: 5.5
s5_pc_vol: 0.184
s5_em_5d_pct: 10.17
s5_div: 0.115
s5_wc_mat: 0.0
s5_updated: "2026-12-23"
tags:
- pillar/energy_materials
- etf/remx
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: e5289f1b2e07075d2cfc405794bd28d64cf0510e04f09f30d2f1a6e70c499a02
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
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.344 / 0.744 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7497 / 0.7715 / 0.972 |
| Primary 0.45d Spread / OI / DTE | 36.45% / 791 / 58 |
| 25d Skew Norm / 5d Delta | -0.0325 / -0.2097 |
| 25d Call Wing (Spread / OI) | 14.07% / 1617.0 |
| 25d Put Wing (Spread / OI) | 60.57% / 377.0 |
| Risk Note |  | convexity_gate: spread 36.5% |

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
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 29.14 | 61.92% | 5.5 | 0.1843 | 10.17% | 0.1147 | 0.0 |

### PRO Anomalies
- **[medium] `volume_spike_anomaly`:** MP shows unusual volume spike: 25.22M vs 10.21M average (2.5x normal), indicating increased interest or potential news catalyst
- **[medium] `analyst_target_divergence`:** Analyst mean target $62.94 was 54% above MP's recorded price of $40.83 (16 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on MP surged to 31% of volume, well above its 20-day avg of 21%
<!-- STAGE5_END -->
