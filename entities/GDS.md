---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -83.89
quant_composite_score: 8.06
market_cap: 2623740975.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 0.0
s5_sv_pct: 71.65
s5_dtc: 9.46
s5_pc_vol: 1.677
s5_em_5d_pct: 9.9
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: d2a0266024ab6083a1666cf3b5fe6592565d0e4bf52d68c218a30a9ae46af850
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -83.89 / 8.06 |
| Market Cap | $2.62B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.46 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.042 / 1.076 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7641 / 0.6766 / 1.129 |
| Primary 0.45d Spread / OI / DTE | 19.05% / 44 / 51 |
| 25d Skew Norm / 5d Delta | 0.0644 / 0.0920 |
| 25d Call Wing (Spread / OI) | 178.95% / 1.0 |
| 25d Put Wing (Spread / OI) | 178.38% / 18.0 |
| Risk Note |  | convexity_gate: spread 19.0%; OI 44 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (2.04%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-29 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 45% / -5.0 |
| 10-K Corpus / Degraded | 10688 chars / No |
| Primary Risk | No bear trap. High distress (Z=0.46), debt burden (5.1x EBITDA), and CB redemption pressure confirm PUT thesis. No fortress balance sheet. |
| Tribunal Summary | PUT thesis supported by AltmanZ 0.46 distress, 5.1x net debt/EBITDA, and RMB 4B CB redemption liability. No fortress cash or FCF buffer. High customer concentration (top 3) and mixed fundamentals (Piotroski 5) increase fragility. No severe bear trap floor detected. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 71.65% | 9.46 | 1.6765 | 9.9% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.68 was 195% above GDS's recorded price of $13.10 (16 analysts)
- **[medium] `sentiment_price_divergence`:** GDS sentiment reads bearish (-1.00) while the share price rose 5.1% on Dec 23
- **[medium] `price_sentiment_divergence`:** GDS price down 2.3% with significantly lower volume (0 vs 1.99M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
