---
ticker: STX
name: "Seagate Technology Holdings plc"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 60.36
quant_composite_score: 80.18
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
s5_d30: -51.39
s5_sv_pct: 36.67
s5_dtc: 1.44
s5_pc_vol: 0.639
s5_em_5d_pct: 11.55
s5_div: 0.274
s5_wc_mat: 0.492
s5_updated: "2026-12-09"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 7a5f3ccae4afe70d7951ee3dea12455e5bb27ea6b442ce1964fa9e53240144c3
---

# Seagate Technology Holdings plc (STX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 60.36 / 80.18 |
| Market Cap | $124.68B (Sweet Spot $2B-$80B: No) |
| Price | 543.12 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.860 / 0.266 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7507 / 1.0472 / 0.717 |
| Primary 0.45d Spread / OI / DTE | 24.97% / 263 / 37 |
| 25d Skew Norm / 5d Delta | 0.2241 / 0.1695 |
| 25d Call Wing (Spread / OI) | 32.64% / 388.0 |
| 25d Put Wing (Spread / OI) | 32.36% / 141.0 |
| Risk Note |  | convexity_gate: spread 25.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 49, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-09)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SNDK]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -51.39 | 36.67% | 1.44 | 0.639 | 11.55% | 0.2736 | 0.492 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNDK]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $975.88 was 89% above STX's recorded price of $513.79 (24 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on STX surged to 81% of volume, well above its 20-day avg of 22%
- **[high] `short_volume_ratio_spike`:** Short selling pressure on STX surged to 108% of volume, well above its 20-day avg of 22%

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.492)
- [MODIFIED] •A limited number of our key customers account for a significant portion of our revenue, and we have been, and may in the future be, adversely affected by reduced, delayed, loss of or canceled purchas
- [ADDED] •Cybersecurity threats, vulnerabilities, and other security events affecting our systems, products, or data, or those of our vendors, suppliers, customers, or other third parties, could have a materia

### Active Narratives
- DOJ Subpoenas Nvidia in China Chip-Smuggling Probes; SanDisk, Micron and Seagate Slip *(sent=-1.0)*
- Nasdaq Closes in Correction Territory With Biggest One-Day Drop Since April 2025 as Chip and AI Stocks Crater *(sent=-0.8813559322033898)*
<!-- STAGE5_END -->
