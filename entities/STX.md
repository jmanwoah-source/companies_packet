---
ticker: STX
name: "Seagate Technology Holdings plc"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 75.75
quant_composite_score: 87.87
market_cap: 116970511940.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -38.87
s5_sv_pct: 47.06
s5_dtc: 1.79
s5_pc_vol: 0.291
s5_em_5d_pct: 10.03
s5_div: -0.101
s5_wc_mat: 0.492
s5_updated: "2026-12-18"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 20f37edd07f9a61b13d1c102224062296a0dd897e1a6c481071e3dbc7032e4a7
---

# Seagate Technology Holdings plc (STX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 75.75 / 87.87 |
| Market Cap | $116.97B (Sweet Spot $2B-$80B: No) |
| Price | 509.54 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.905 / 0.063 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7035 / 1.1339 / 0.620 |
| Primary 0.45d Spread / OI / DTE | 28.64% / 1 / 42 |
| 25d Skew Norm / 5d Delta | 0.0606 / -0.0064 |
| 25d Call Wing (Spread / OI) | 58.10% / 9.0 |
| 25d Put Wing (Spread / OI) | 45.11% / 2.0 |
| Risk Note |  | convexity_gate: spread 28.6%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 40, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-18)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SNDK]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -38.87 | 47.06% | 1.79 | 0.291 | 10.03% | -0.1014 | 0.492 |

### PRO Anomalies
- **[medium] `analyst_called_it`:** STX rose 25.0% over the 5 sessions to Dec 17. B of A Securities raised its price target to $1200 on Oct 21, 50 days before the move began. Of the 8 firms that published a price target on STX in the 90 days before the move, 4 had revised upward, 4 had revised downward and 0 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $975.88 was 54% above STX's recorded price of $630.78 (24 analysts)
- **[high] `options_pc_ratio_extreme`:** STX put/call volume ratio fell to the 1st percentile of its 1-year range (0.29): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.492)
- [MODIFIED] •A limited number of our key customers account for a significant portion of our revenue, and we have been, and may in the future be, adversely affected by reduced, delayed, loss of or canceled purchas
- [ADDED] •Cybersecurity threats, vulnerabilities, and other security events affecting our systems, products, or data, or those of our vendors, suppliers, customers, or other third parties, could have a materia

### Active Narratives
- Nasdaq Closes in Correction Territory With Biggest One-Day Drop Since April 2025 as Chip and AI Stocks Crater *(sent=-0.8813559322033898)*
- Sandisk stock split: 8-for-1 changes the share count, not the business. The 378% quarter was price, not volume *(sent=0.0)*
<!-- STAGE5_END -->
