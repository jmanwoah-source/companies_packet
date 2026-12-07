---
ticker: STX
name: "Seagate Technology Holdings plc"
pillar: AI_INFRA
tier: GOLDEN
net_score: 90.32
quant_composite_score: 95.16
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
s5_d30: 0.0
s5_sv_pct: 26.9
s5_dtc: 1.44
s5_pc_vol: 0.735
s5_em_5d_pct: 11.2
s5_div: 0.219
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 1a11e13e91193f7434a04ba59dd48964aac28f635d3e68f003bed46439bc26a5
---

# Seagate Technology Holdings plc (STX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 90.32 / 95.16 |
| Market Cap | $124.68B (Sweet Spot $2B-$80B: No) |
| Price | 543.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.345 / 0.080 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8130 / 1.0833 / 0.750 |
| Primary 0.45d Spread / OI / DTE | 30.29% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.0918 / 0.0229 |
| 25d Call Wing (Spread / OI) | 62.67% / 0.0 |
| 25d Put Wing (Spread / OI) | 41.77% / 0.0 |
| Risk Note |  | convexity_gate: spread 30.3%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 51, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[SNDK]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 0.0 | 26.9% | 1.44 | 0.7347 | 11.2% | 0.2189 | None |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $979.00 was 80% above STX's recorded price of $543.12 (24 analysts)
- **[medium] `analyst_called_it`:** STX rose 23.2% over the 5 sessions to Dec 3. B of A Securities raised its price target to $1200 on Oct 21, 35 days before the move began. Of the 8 firms that published a price target on STX in the 90 days before the move, 4 had revised upward, 4 had revised downward and 0 left targets unchanged.
- **[medium] `options_pc_ratio_extreme`:** STX put/call volume ratio fell to the 1st percentile of its 1-year range (0.43): call activity is unusually dominant relative to this stock's own history.

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.492)
- [MODIFIED] •A limited number of our key customers account for a significant portion of our revenue, and we have been, and may in the future be, adversely affected by reduced, delayed, loss of or canceled purchas
- [ADDED] •Cybersecurity threats, vulnerabilities, and other security events affecting our systems, products, or data, or those of our vendors, suppliers, customers, or other third parties, could have a materia

### Active Narratives
- DOJ Subpoenas Nvidia in China Chip-Smuggling Probes; SanDisk, Micron and Seagate Slip *(sent=-1.0)*
- Nasdaq Closes in Correction Territory With Biggest One-Day Drop Since April 2025 as Chip and AI Stocks Crater *(sent=-0.8813559322033898)*
<!-- STAGE5_END -->
