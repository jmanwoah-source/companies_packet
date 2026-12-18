---
ticker: WOLF
name: "Wolfspeed Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -89.32
quant_composite_score: 5.34
market_cap: 955364885.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 28.65
s5_sv_pct: 52.94
s5_dtc: 10.6
s5_pc_vol: 0.234
s5_em_5d_pct: 14.57
s5_div: -0.275
s5_wc_mat: 0.751
s5_updated: "2026-12-18"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/small
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: 0ea8550fafa1e5d9df5344ee90e2163729f6b531a0eb653db6879c2e2efa0c3d
---

# Wolfspeed Inc. (WOLF)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -89.32 / 5.34 |
| Market Cap | $955.4M (Sweet Spot $2B-$80B: No) |
| Price | 17.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.061 / 1.282 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9546 / 1.6461 / 0.580 |
| Primary 0.45d Spread / OI / DTE | 29.06% / 10 / 42 |
| 25d Skew Norm / 5d Delta | -0.0110 / N/A |
| 25d Call Wing (Spread / OI) | 44.27% / 30.0 |
| 25d Put Wing (Spread / OI) | 46.58% / 1.0 |
| Risk Note |  | convexity_gate: spread 29.1%; OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-03 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (0.75%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-09 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 45% / -5.0 |
| 10-K Corpus / Degraded | 14610 chars / No |
| Primary Risk | Conditional $1.5B DoD loan and Ch11 emergence provide liquidity floor. AI/EV demand absorption cited. High short interest (113%) risks squeeze. |
| Tribunal Summary | PUT thesis challenged by Ch11 restructuring completion and massive $1.5B government loan commitment. Management cites AI data center demand absorbing capacity. Short squeeze risk elevated (113% short vol). |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[NVTS]], [[ON]], [[STM]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 28.65 | 52.94% | 10.6 | 0.2343 | 14.57% | -0.275 | 0.751 |

### PRO Anomalies
- **[high] `analyst_called_it`:** WOLF rose 60.0% over the 5 sessions to Dec 17. Christopher Rolland at Susquehanna raised its price target to $25 on Oct 21, 50 days before the move began. Of the 1 firm that published a price target on WOLF in the 90 days before the move, 1 had revised upward, 0 had revised downward and 0 left targets unchanged.
- **[high] `mention_anomaly`:** WOLF experiencing extreme mention volume spike: 90 mentions (5.1σ above its recent baseline)
- **[high] `volume_anomaly`:** WOLF SentiSense Score is far above its recent baseline: 67.1 (4.4σ)

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.751)
- [MODIFIED] Our business, financial condition, operating results and stock price can be materially and adversely affected by a number of factors, whether currently known or unknown, including but not limited to t
<!-- STAGE5_END -->
