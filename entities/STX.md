---
ticker: STX
name: "Seagate Technology Holdings plc"
pillar: AI_INFRA
tier: GOLDEN
net_score: 77.83
quant_composite_score: 88.92
market_cap: 116998059260.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "OK"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 24.88
s5_dtc: 1.44
s5_pc_vol: 1.2
s5_em_5d_pct: 12.16
s5_div: 0.029
s5_wc_mat: 0.492
s5_updated: "2026-11-29"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 8e7e870ead3d29f6d856c0a8dfc92d66c5243c1dd66b95b9e7aa9ae0c3f8e648
---

# Seagate Technology Holdings plc (STX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 77.83 / 88.92 |
| Market Cap | $117.00B (Sweet Spot $2B-$80B: No) |
| Price | 509.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / OK |
| Bull / Bear Edge | 0.994 / 0.109 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7828 / 1.2187 / 0.642 |
| Primary 0.45d Spread / OI / DTE | 22.27% / 484 / 48 |
| 25d Skew Norm / 5d Delta | 0.1924 / N/A |
| 25d Call Wing (Spread / OI) | 12.74% / 308.0 |
| 25d Put Wing (Spread / OI) | 7.22% / 138.0 |
| Risk Note |  | convexity_gate: spread 22.3% |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 60, tag: CLEAN_WINDOW)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 8246 chars / No |
| Primary Risk | No bull traps detected. Strong earnings momentum, fortress balance sheet, and clear AI data center tailwinds. |
| Tribunal Summary | CALL thesis is robust. Key risks are macro/geopolitical (noted in 10-K) but currently outweighed by 60% revenue growth and record margins. No dilution or concentration risks found. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-11-29)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SNDK]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 24.88% | 1.44 | 1.2002 | 12.16% | 0.0295 | 0.492 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNDK]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $1004.42 sits 97% above current price $509.66 for STX (24 analysts)
- **[medium] `options_skew_extreme`:** STX 25-delta skew steepened to the 100th percentile of its 1-year range: demand for downside protection is unusually strong.
- **[medium] `price_sentiment_divergence`:** STX price up 7.9% with lower than average volume (2.55M vs 4.66M average, 0.5x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.492)
- [MODIFIED] •A limited number of our key customers account for a significant portion of our revenue, and we have been, and may in the future be, adversely affected by reduced, delayed, loss of or canceled purchas
- [ADDED] •Cybersecurity threats, vulnerabilities, and other security events affecting our systems, products, or data, or those of our vendors, suppliers, customers, or other third parties, could have a materia

### Active Narratives
- Nasdaq Closes in Correction Territory With Biggest One-Day Drop Since April 2025 as Chip and AI Stocks Crater *(sent=-0.8813559322033898)*
- Sandisk stock split: 8-for-1 changes the share count, not the business. The 378% quarter was price, not volume *(sent=0.0)*
<!-- STAGE5_END -->
