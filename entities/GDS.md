---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -85.28
quant_composite_score: 7.36
market_cap: 2662726725.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.56
s5_sv_pct: 74.22
s5_dtc: 3.03
s5_pc_vol: 0.641
s5_em_5d_pct: 13.54
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-23"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 91ee1afb02f3d7807f93f073073ef732fa1717bb384aeb101a09d34db0f1fecd
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -85.28 / 7.36 |
| Market Cap | $2.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.017 / 1.093 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.6881 / 0.7176 / 0.959 |
| Primary 0.45d Spread / OI / DTE | 69.77% / 0 / 58 |
| 25d Skew Norm / 5d Delta | 0.1995 / 0.2449 |
| 25d Call Wing (Spread / OI) | 180.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 169.81% / 16.0 |
| Risk Note |  | convexity_gate: spread 69.8%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (2.23%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-10 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 10695 chars / No |
| Primary Risk | No fortress balance sheet (Z=0.45). No backlog inflection. High short interest confirms bearish consensus. No buyout floor. Distress thesis holds. |
| Tribunal Summary | GDS shows severe distress (Z=0.45) with no liquidity cushion. CapEx cut reflects caution, not strength. Customer concentration is severe (top 3). Short interest spike (102% vol) confirms bearish sentiment. No evidence of a rebound floor or hidden backlog inflection. PUT thesis remains valid. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.56 | 74.22% | 3.03 | 0.6414 | 13.54% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.45 was 191% above GDS's recorded price of $13.17 (16 analysts)
- **[medium] `short_interest_spike`:** Short interest in GDS rose 32% to 19.22M shares (~3.0 days to cover)
- **[medium] `sentiment_price_divergence`:** GDS sentiment reads bullish (0.50) while the share price fell 6.5% on Dec 22
<!-- STAGE5_END -->
