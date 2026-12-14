---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -86.72
quant_composite_score: 6.64
market_cap: 2475595125.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 4.01
s5_sv_pct: 44.51
s5_dtc: 3.03
s5_pc_vol: 2.428
s5_em_5d_pct: 16.29
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 4d1d94a1edb61aa49eb5c18466f1f14aa5ecf368d32e05fd413c7f8bf650bce4
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -86.72 / 6.64 |
| Market Cap | $2.48B (Sweet Spot $2B-$80B: Yes) |
| Price | 12.70 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.051 / 1.174 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7763 / 0.9438 / 0.823 |
| Primary 0.45d Spread / OI / DTE | 84.21% / 123 / 32 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 120.00% / 382.0 |
| Risk Note |  | convexity_gate: spread 84.2% |

## Catalyst & Constituent ETFs

- Earnings: 2026-11-25 (days: -19, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 44.51% | 3.03 | 2.428 | 16.29% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.52 was 203% above GDS's recorded price of $12.70 (16 analysts)
- **[medium] `short_interest_spike`:** Short interest in GDS rose 32% to 19.22M shares (~3.0 days to cover)
- **[medium] `price_sentiment_divergence`:** GDS price down 5.1% with significantly lower volume (1.95M vs 4.41M average, 0.4x), weak move that may not be sustainable
<!-- STAGE5_END -->
