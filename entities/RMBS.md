---
ticker: RMBS
name: "Rambus Inc."
pillar: SEMI_SUBSYSTEMS
tier: EMERGING_EDGE
net_score: 87.47
quant_composite_score: 93.74
market_cap: 8312791520.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 0.17
s5_sv_pct: 40.44
s5_dtc: 2.52
s5_pc_vol: 0.24
s5_em_5d_pct: 9.35
s5_div: 0.352
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/emerging_edge
- gate/note_convexity
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: d04036d55489f85cb5736184cd0dba18a267a4f07b82418457ee0c32d7fed4c5
---

# Rambus Inc. (RMBS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 87.47 / 93.74 |
| Market Cap | $8.31B (Sweet Spot $2B-$80B: Yes) |
| Price | 77.62 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 1.150 / 0.000 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: empty option chain |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-01 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.72%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 7845 chars / No |
| Primary Risk | Clean bull case: Record Q3 results, strong balance sheet (AltmanZ 35.73), no dilution/churn risks. Thin short wing is minor liquidity risk. |
| Tribunal Summary | Thesis holds. Record Q3 execution, fortress balance sheet, and AI tailwinds support CALL. Thin short wing limits upside liquidity but fundamental momentum is strong. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ALAB]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.17 | 40.44% | 2.52 | 0.2401 | 9.35% | 0.3521 | None |

### PRO Anomalies
- **[medium] `analyst_called_it`:** RMBS rose 22.1% over the 5 sessions to Dec 3. Mehdi Hosseini at Susquehanna raised its price target to $103 on Oct 27, 29 days before the move began. Of the 3 firms that published a price target on RMBS in the 90 days before the move, 1 had revised upward, 1 had revised downward and 1 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $140.57 was 67% above RMBS's $84.07 price on Dec 4 (7 analysts)
- **[medium] `volume_spike_anomaly`:** RMBS shows unusual volume spike: 3.52M vs 1.46M average (2.4x normal), indicating increased interest or potential news catalyst

### Active Narratives
- Tesla and Lumentum Shares Surge Amid Analyst Upgrades and Buy Ratings *(sent=0.5454545454545454)*
<!-- STAGE5_END -->
