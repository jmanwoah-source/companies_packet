---
ticker: LDOS
name: "Leidos Holdings, Inc."
pillar: DEFENSE
tier: NEUTRAL
net_score: 69.57
quant_composite_score: 84.78
market_cap: 17272052100.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -7.58
s5_sv_pct: 51.85
s5_dtc: 4.0
s5_pc_vol: 1.649
s5_em_5d_pct: 4.95
s5_div: 0.055
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/defense
- etf/jedi
- etf/shld
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: df8013f4233902b974adea7daf47807913313069eba89b6babec63dc5b35f02e
---

# Leidos Holdings, Inc. (LDOS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 69.57 / 84.78 |
| Market Cap | $17.27B (Sweet Spot $2B-$80B: Yes) |
| Price | 141.58 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.895 / 0.165 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3680 / 0.3464 / 1.062 |
| Primary 0.45d Spread / OI / DTE | 21.69% / 37 / 32 |
| 25d Skew Norm / 5d Delta | 0.1687 / -0.0320 |
| 25d Call Wing (Spread / OI) | 33.66% / 272.0 |
| 25d Put Wing (Spread / OI) | 69.09% / 26.0 |
| Risk Note |  | convexity_gate: spread 21.7%; OI 37 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: SHLD (2.91%), JEDI (1.33%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-02 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 13984 chars / No |
| Primary Risk | FCF down 30% YoY signals margin pressure; VA contract outcome is binary risk with draft RFP uncertainty. |
| Tribunal Summary | Strong book-to-bill (1.2x) and fortress balance sheet (AltmanZ 3.15) support the call thesis. However, the 30% FCF decline and pending VA contract RFP introduce margin and binary execution risks that temper the bullish conviction for a 30-60 DTE horizon. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[CACI]], [[LHX]], [[PSN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -7.58 | 51.85% | 4.0 | 1.6486 | 4.95% | 0.0553 | 0.0 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LHX]]

### PRO Anomalies
- **[medium] `options_pc_ratio_extreme`:** LDOS put/call volume ratio reached the 95th percentile of its 1-year range (1.65): put activity is unusually heavy relative to this stock's own history.
- **[medium] `options_pc_ratio_extreme`:** LDOS put/call volume ratio reached the 95th percentile of its 1-year range (1.65): put activity is unusually heavy relative to this stock's own history.
- **[high] `short_volume_ratio_spike`:** Short selling pressure on LDOS surged to 231% of volume, well above its 20-day avg of 16%

### Active Narratives
- BofA Downgrades Leidos Holdings Amidst Healthcare Challenges *(sent=-0.7142857142857143)*
- Chip Stocks Rally Premarket, Cathie Wood Trims AMD Holding *(sent=0.5714285714285714)*
<!-- STAGE5_END -->
