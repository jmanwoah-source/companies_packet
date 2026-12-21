---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -72.76
quant_composite_score: 13.62
market_cap: 2662726725.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -3.44
s5_sv_pct: 54.95
s5_dtc: 3.03
s5_pc_vol: 15.194
s5_em_5d_pct: 10.93
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 3d45a33d1882215df02353ea73d6549922dd783e389482cfea4a432f9863b24e
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -72.76 / 13.62 |
| Market Cap | $2.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.056 / 0.841 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 1.0417 / 0.8937 / 1.166 |
| Primary 0.45d Spread / OI / DTE | 129.41% / 0 / 60 |
| 25d Skew Norm / 5d Delta | -0.0592 / 0.1192 |
| 25d Call Wing (Spread / OI) | 184.00% / 0.0 |
| 25d Put Wing (Spread / OI) | 25.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 129.4%; OI 0 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -3.44 | 54.95% | 3.03 | 15.1937 | 10.93% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.45 was 166% above GDS's recorded price of $14.40 (16 analysts)
- **[medium] `short_interest_spike`:** Short interest in GDS rose 32% to 19.22M shares (~3.0 days to cover)
- **[medium] `price_sentiment_divergence`:** GDS price up 10.5% with significantly lower volume (0 vs 3.14M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
