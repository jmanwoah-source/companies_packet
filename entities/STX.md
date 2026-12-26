---
ticker: STX
name: "Seagate Technology Holdings plc"
pillar: AI_INFRA
tier: NEUTRAL
net_score: 76.08
quant_composite_score: 88.04
market_cap: 137973047830.0
execution_sweet_spot: false
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 21.24
s5_sv_pct: 53.58
s5_dtc: 1.63
s5_pc_vol: 1.132
s5_em_5d_pct: 9.01
s5_div: 0.24
s5_wc_mat: 0.492
s5_updated: "2026-12-25"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
- signal/skew_extreme
wiki_state_hash: 7f80d6799a177f0c9cd81eebaa437846e0c31119d53ccfb3c20640bdeb90ceb5
---

# Seagate Technology Holdings plc (STX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 76.08 / 88.04 |
| Market Cap | $137.97B (Sweet Spot $2B-$80B: No) |
| Price | 601.03 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / OK |
| Bull / Bear Edge | 0.971 / 0.122 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6804 / 0.8892 / 0.765 |
| Primary 0.45d Spread / OI / DTE | 17.72% / 111 / 57 |
| 25d Skew Norm / 5d Delta | 0.0547 / -0.0059 |
| 25d Call Wing (Spread / OI) | 17.62% / 130.0 |
| 25d Put Wing (Spread / OI) | 11.39% / 190.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 32, tag: PRE_EARNINGS_RUNUP)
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
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[SNDK]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 21.24 | 53.58% | 1.63 | 1.1319 | 9.01% | 0.2399 | 0.492 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $957.96 was 59% above STX's recorded price of $601.03 (24 analysts)
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on STX surged to 36% of volume, well above its 20-day avg of 19%
- **[medium] `volume_drop_anomaly`:** STX shows unusual volume drop: 1.50M vs 3.66M average (0.4x normal), indicating decreased interest or consolidation phase

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.492)
- [MODIFIED] •A limited number of our key customers account for a significant portion of our revenue, and we have been, and may in the future be, adversely affected by reduced, delayed, loss of or canceled purchas
- [ADDED] •Cybersecurity threats, vulnerabilities, and other security events affecting our systems, products, or data, or those of our vendors, suppliers, customers, or other third parties, could have a materia

### Active Narratives
- Nasdaq Closes in Correction Territory With Biggest One-Day Drop Since April 2025 as Chip and AI Stocks Crater *(sent=-0.8813559322033898)*
- Sandisk stock split: 8-for-1 changes the share count, not the business. The 378% quarter was price, not volume *(sent=0.0)*
<!-- STAGE5_END -->
