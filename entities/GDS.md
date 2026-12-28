---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: NEUTRAL
net_score: -68.43
quant_composite_score: 15.79
market_cap: 2623740975.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -2.16
s5_sv_pct: 61.45
s5_dtc: 9.46
s5_pc_vol: 8.659
s5_em_5d_pct: 10.45
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-28"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 6600a4d1994c8779323eb52abc9565c7b4748cb9b39cb6ce2e663b0e434f3ba1
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -68.43 / 15.79 |
| Market Cap | $2.62B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.46 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.087 / 0.799 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8292 / 0.6765 / 1.226 |
| Primary 0.45d Spread / OI / DTE | 120.00% / 23 / 53 |
| 25d Skew Norm / 5d Delta | -0.1989 / -0.3984 |
| 25d Call Wing (Spread / OI) | 183.33% / 1.0 |
| 25d Put Wing (Spread / OI) | 50.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 120.0%; OI 23 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (2.04%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-24 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 10689 chars / No |
| Primary Risk | High leverage (5.1x), imminent CB redemption, and CapEx cut confirm fragility. No fortress balance sheet to support a rebound floor. |
| Tribunal Summary | GDS exhibits severe financial distress (AltmanZ 0.47) with 5.1x net debt/EBITDA and a looming RMB 4B CB redemption. CapEx guidance was cut, signaling reduced investment or timing shifts. High customer concentration (top 3) and thin liquidity create a fragile floor, supporting the PUT thesis rather than a bear trap. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-28)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -2.16 | 61.45% | 9.46 | 8.6585 | 10.45% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.57 was 186% above GDS's recorded price of $13.46 (16 analysts)
- **[medium] `sentiment_price_divergence`:** GDS sentiment reads bearish (-1.00) while the share price rose 5.1% on Dec 23
- **[medium] `short_interest_spike`:** Short interest in GDS rose 32% to 19.22M shares (~3.0 days to cover)
<!-- STAGE5_END -->
