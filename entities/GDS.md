---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: WATCHLIST
net_score: -85.28
quant_composite_score: 7.36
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
s5_d30: -2.16
s5_sv_pct: 62.3
s5_dtc: 9.46
s5_pc_vol: 12.829
s5_em_5d_pct: 10.45
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-29"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
wiki_state_hash: 4c7093884cee705fc3635140c2b973a8fab36a9a0cfd641cefd5c7b963db493c
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -85.28 / 7.36 |
| Market Cap | $2.62B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.46 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.017 / 1.093 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7640 / 0.6718 / 1.137 |
| Primary 0.45d Spread / OI / DTE | 21.28% / 44 / 52 |
| 25d Skew Norm / 5d Delta | 0.2385 / 0.2661 |
| 25d Call Wing (Spread / OI) | 171.43% / 1.0 |
| 25d Put Wing (Spread / OI) | 177.14% / 18.0 |
| Risk Note |  | convexity_gate: spread 21.3%; OI 44 < 100 |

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
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.16 | 62.3% | 9.46 | 12.8286 | 10.45% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.57 was 187% above GDS's recorded price of $13.41 (16 analysts)
- **[medium] `sentiment_price_divergence`:** GDS sentiment reads bearish (-1.00) while the share price rose 5.1% on Dec 23
- **[medium] `short_interest_spike`:** Short interest in GDS rose 32% to 19.22M shares (~3.0 days to cover)
<!-- STAGE5_END -->
