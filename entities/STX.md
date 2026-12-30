---
ticker: STX
name: "Seagate Technology Holdings plc"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 71.58
quant_composite_score: 85.79
market_cap: 137973047830.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -29.14
s5_sv_pct: 58.17
s5_dtc: 1.63
s5_pc_vol: 0.883
s5_em_5d_pct: 10.24
s5_div: -0.053
s5_wc_mat: 0.492
s5_updated: "2026-12-30"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: bb2a27708778b0a5523458da009cf42e577dab172f001c0b401b4d82362d9f6c
---

# Seagate Technology Holdings plc (STX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 71.58 / 85.79 |
| Market Cap | $137.97B (Sweet Spot $2B-$80B: No) |
| Price | 601.03 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.869 / 0.105 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7221 / 0.7796 / 0.926 |
| Primary 0.45d Spread / OI / DTE | 22.86% / 55 / 51 |
| 25d Skew Norm / 5d Delta | 0.0389 / -0.0158 |
| 25d Call Wing (Spread / OI) | 36.14% / 347.0 |
| 25d Put Wing (Spread / OI) | 31.37% / 189.0 |
| Risk Note |  | convexity_gate: spread 22.9%; OI 55 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 28, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 10296 chars / No |
| Primary Risk | 10-K explicitly warns that limited key customers account for significant revenue; loss/delay could adversely affect results. |
| Tribunal Summary | Strong momentum (+60% rev growth, record margins) and fortress balance sheet (AltmanZ 14.19) support CALL thesis. However, explicit 10-K warning regarding high customer concentration creates a binary risk if top cloud providers cut capex or shift suppliers, potentially invalidating the growth trajectory within the 30-60 DTE window. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SNDK]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -29.14 | 58.17% | 1.63 | 0.8826 | 10.24% | -0.0533 | 0.492 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNDK]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $957.96 was 58% above STX's recorded price of $602.76 (24 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on STX surged to 37% of volume, well above its 20-day avg of 21%
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on STX surged to 34% of volume, well above its 20-day avg of 20%

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.492)
- [MODIFIED] •A limited number of our key customers account for a significant portion of our revenue, and we have been, and may in the future be, adversely affected by reduced, delayed, loss of or canceled purchas
- [ADDED] •Cybersecurity threats, vulnerabilities, and other security events affecting our systems, products, or data, or those of our vendors, suppliers, customers, or other third parties, could have a materia

### Active Narratives
- Nasdaq Closes in Correction Territory With Biggest One-Day Drop Since April 2025 as Chip and AI Stocks Crater *(sent=-0.8813559322033898)*
- Sandisk stock split: 8-for-1 changes the share count, not the business. The 378% quarter was price, not volume *(sent=0.0)*
<!-- STAGE5_END -->
