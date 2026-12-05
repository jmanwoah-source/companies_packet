---
ticker: STX
name: "Seagate Technology Holdings plc"
pillar: AI_INFRA
tier: GOLDEN
net_score: 92.65
quant_composite_score: 96.32
market_cap: 124679170320.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 8.14
s5_sv_pct: 38.03
s5_dtc: 1.44
s5_pc_vol: 0.427
s5_em_5d_pct: 11.0
s5_div: 0.127
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 7b33df407c0270325b929cc66c38b8f4a927b387270b15e236f7528f16f0a26c
---

# Seagate Technology Holdings plc (STX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 92.65 / 96.32 |
| Market Cap | $124.68B (Sweet Spot $2B-$80B: No) |
| Price | 543.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.415 / 0.027 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7731 / 1.2312 / 0.628 |
| Primary 0.45d Spread / OI / DTE | 34.14% / 1 / 49 |
| 25d Skew Norm / 5d Delta | 0.0546 / -0.1378 |
| 25d Call Wing (Spread / OI) | 41.60% / 0.0 |
| 25d Put Wing (Spread / OI) | 30.97% / 0.0 |
| Risk Note |  | convexity_gate: spread 34.1%; OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 53, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SNDK]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 8.14 | 38.03% | 1.44 | 0.4275 | 11.0% | 0.1267 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNDK]], [[WDC]]

### PRO Anomalies
- **[medium] `analyst_called_it`:** STX rose 23.2% over the 5 sessions to Dec 3. B of A Securities raised its price target to $1200 on Oct 21, 35 days before the move began. Of the 8 firms that published a price target on STX in the 90 days before the move, 4 had revised upward, 4 had revised downward and 0 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $979.00 was 68% above STX's $581.69 price on Dec 4 (24 analysts)
- **[medium] `options_pc_ratio_extreme`:** STX put/call volume ratio fell to the 1st percentile of its 1-year range (0.43): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.492)
- [MODIFIED] •A limited number of our key customers account for a significant portion of our revenue, and we have been, and may in the future be, adversely affected by reduced, delayed, loss of or canceled purchas
- [ADDED] •Cybersecurity threats, vulnerabilities, and other security events affecting our systems, products, or data, or those of our vendors, suppliers, customers, or other third parties, could have a materia

### Active Narratives
- DOJ Subpoenas Nvidia in China Chip-Smuggling Probes; SanDisk, Micron and Seagate Slip *(sent=-1.0)*
- Western Digital and Seagate rebound as analysts call Toshiba capacity selloff overdone *(sent=0.8)*
<!-- STAGE5_END -->
