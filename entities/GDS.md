---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -85.27
quant_composite_score: 7.36
market_cap: 2475595125.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 14.64
s5_sv_pct: 60.16
s5_dtc: 3.03
s5_pc_vol: 31.161
s5_em_5d_pct: 10.65
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: d6d0836f11cd182f391b3a8c78ead9650df8d890b7a92872350680431739df8d
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -85.27 / 7.36 |
| Market Cap | $2.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.103 / 1.179 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6716 / 0.9436 / 0.712 |
| Primary 0.45d Spread / OI / DTE | 83.87% / 185 / 31 |
| 25d Skew Norm / 5d Delta | -0.0896 / 0.0272 |
| 25d Call Wing (Spread / OI) | 163.64% / 139.0 |
| 25d Put Wing (Spread / OI) | 120.00% / 382.0 |
| Risk Note |  | convexity_gate: spread 83.9% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-25 (days: -20, tag: CLEAN_WINDOW)
- Constituent ETFs: DTCR (2.05%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-10 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 10695 chars / No |
| Primary Risk | No fortress balance sheet (Z=0.45). No backlog inflection. High short interest confirms bearish consensus. No buyout floor. Distress thesis holds. |
| Tribunal Summary | GDS shows severe distress (Z=0.45) with no liquidity cushion. CapEx cut reflects caution, not strength. Customer concentration is severe (top 3). Short interest spike (102% vol) confirms bearish sentiment. No evidence of a rebound floor or hidden backlog inflection. PUT thesis remains valid. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 14.64 | 60.16% | 3.03 | 31.1613 | 10.65% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.47 was 207% above GDS's recorded price of $12.50 (16 analysts)
- **[medium] `short_interest_spike`:** Short interest in GDS rose 32% to 19.22M shares (~3.0 days to cover)
- **[medium] `volume_drop_anomaly`:** GDS shows unusual volume drop: 1.55M vs 3.77M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
