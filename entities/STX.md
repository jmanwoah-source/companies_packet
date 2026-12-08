---
ticker: STX
name: "Seagate Technology Holdings plc"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 67.18
quant_composite_score: 83.59
market_cap: 124679170320.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -44.0
s5_sv_pct: 34.82
s5_dtc: 1.44
s5_pc_vol: 0.751
s5_em_5d_pct: 12.03
s5_div: 0.262
s5_wc_mat: 0.492
s5_updated: "2026-12-08"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/normal
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 149e21199cf182179cadc14d4c3917ec27bebbc043b44e359d3b55a1c71ce78c
---

# Seagate Technology Holdings plc (STX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 67.18 / 83.59 |
| Market Cap | $124.68B (Sweet Spot $2B-$80B: No) |
| Price | 543.12 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.852 / 0.160 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8173 / 1.0925 / 0.748 |
| Primary 0.45d Spread / OI / DTE | 11.71% / 141 / 38 |
| 25d Skew Norm / 5d Delta | 0.0470 / -0.0076 |
| 25d Call Wing (Spread / OI) | 44.99% / 316.0 |
| 25d Put Wing (Spread / OI) | 9.87% / 163.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SNDK]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -44.0 | 34.82% | 1.44 | 0.7515 | 12.03% | 0.2621 | 0.492 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $975.88 was 91% above STX's recorded price of $509.63 (24 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on STX surged to 108% of volume, well above its 20-day avg of 22%
- **[medium] `price_sentiment_divergence`:** STX price down 6.2% with lower than average volume (2.77M vs 4.21M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.492)
- [MODIFIED] •A limited number of our key customers account for a significant portion of our revenue, and we have been, and may in the future be, adversely affected by reduced, delayed, loss of or canceled purchas
- [ADDED] •Cybersecurity threats, vulnerabilities, and other security events affecting our systems, products, or data, or those of our vendors, suppliers, customers, or other third parties, could have a materia

### Active Narratives
- DOJ Subpoenas Nvidia in China Chip-Smuggling Probes; SanDisk, Micron and Seagate Slip *(sent=-1.0)*
- Nasdaq Closes in Correction Territory With Biggest One-Day Drop Since April 2025 as Chip and AI Stocks Crater *(sent=-0.8813559322033898)*
<!-- STAGE5_END -->
