---
ticker: GDS
name: "GDS Holdings Limited"
pillar: AI_INFRA
tier: WATCHLIST
net_score: -81.17
quant_composite_score: 9.41
market_cap: 2662726725.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -19.31
s5_sv_pct: 66.77
s5_dtc: 3.03
s5_pc_vol: 0.071
s5_em_5d_pct: 10.65
s5_div: null
s5_wc_mat: null
s5_updated: "2026-12-24"
tags:
- pillar/ai_infra
- etf/dtcr
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/watchlist
- gate/note_low_liq
wiki_state_hash: f29e02b129ed0f337374f59bbd6b21bd7c872f3fa93fbc8fd2a4ec868c0f57d7
---

# GDS Holdings Limited (GDS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | WATCHLIST |
| Net Score / Quant Composite | -81.17 / 9.41 |
| Market Cap | $2.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 13.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.073 / 1.035 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7244 / 0.6692 / 1.083 |
| Primary 0.45d Spread / OI / DTE | 40.00% / 20 / 57 |
| 25d Skew Norm / 5d Delta | -0.0276 / N/A |
| 25d Call Wing (Spread / OI) | 78.26% / 1.0 |
| 25d Put Wing (Spread / OI) | 72.00% / 0.0 |
| Risk Note |  | convexity_gate: spread 40.0%; OI 20 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: DTCR (2.23%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-24 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 10689 chars / No |
| Primary Risk | High leverage (5.1x), imminent CB redemption, and CapEx cut confirm fragility. No fortress balance sheet to support a rebound floor. |
| Tribunal Summary | GDS exhibits severe financial distress (AltmanZ 0.47) with 5.1x net debt/EBITDA and a looming RMB 4B CB redemption. CapEx guidance was cut, signaling reduced investment or timing shifts. High customer concentration (top 3) and thin liquidity create a fragile floor, supporting the PUT thesis rather than a bear trap. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[DLR]], [[EQIX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -19.31 | 66.77% | 3.03 | 0.0714 | 10.65% | None | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $38.59 was 178% above GDS's recorded price of $13.84 (16 analysts)
- **[medium] `short_interest_spike`:** Short interest in GDS rose 32% to 19.22M shares (~3.0 days to cover)
- **[medium] `sentiment_price_divergence`:** GDS sentiment reads bearish (-1.00) while the share price rose 5.1% on Dec 23
<!-- STAGE5_END -->
