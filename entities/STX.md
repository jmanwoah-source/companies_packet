---
ticker: STX
name: "Seagate Technology Holdings plc"
pillar: AI_INFRA
tier: GOLDEN
net_score: 81.31
quant_composite_score: 90.65
market_cap: 116998059260.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -37.93
s5_sv_pct: 46.58
s5_dtc: 1.44
s5_pc_vol: 1.037
s5_em_5d_pct: 10.72
s5_div: 0.001
s5_wc_mat: 0.492
s5_updated: "2026-12-03"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/golden
- gate/note_low_liq
- signal/filing_risk
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 45b2c103ea90688e368df390fc39b752a0082cb3d0b95c13b510e5aa303c89f3
---

# Seagate Technology Holdings plc (STX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | GOLDEN |
| Net Score / Quant Composite | 81.31 / 90.65 |
| Market Cap | $117.00B (Sweet Spot $2B-$80B: No) |
| Price | 509.66 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.026 / 0.060 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7381 / 1.2682 / 0.582 |
| Primary 0.45d Spread / OI / DTE | 24.04% / 0 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 46.64% / 0.0 |
| Risk Note |  | convexity_gate: spread 24.0%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-27 (days: 55, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SNDK]], [[WDC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -37.93 | 46.58% | 1.44 | 1.0371 | 10.72% | 0.0011 | 0.492 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNDK]], [[WDC]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $979.00 sat 69% above STX's price of $577.38 when this signal was computed (24 analysts)
- **[medium] `price_sentiment_divergence`:** STX price down 2.7% with lower than average volume (3.40M vs 4.32M average, 0.8x), weak move that may not be sustainable
- **[medium] `analyst_called_it`:** STX rose 23.3% over the 5 sessions to Nov 30. B of A Securities raised its price target to $1200 on Oct 21, 30 days before the move began. Of the 8 firms that published a price target on STX in the 90 days before the move, 4 had revised upward, 4 had revised downward and 0 left targets unchanged.

### SEC Item 1A Risk Diff (10-Q 2026-10-29, mat=0.492)
- [MODIFIED] •A limited number of our key customers account for a significant portion of our revenue, and we have been, and may in the future be, adversely affected by reduced, delayed, loss of or canceled purchas
- [ADDED] •Cybersecurity threats, vulnerabilities, and other security events affecting our systems, products, or data, or those of our vendors, suppliers, customers, or other third parties, could have a materia

### Active Narratives
- Nasdaq Closes in Correction Territory With Biggest One-Day Drop Since April 2025 as Chip and AI Stocks Crater *(sent=-0.8813559322033898)*
- Sandisk stock split: 8-for-1 changes the share count, not the business. The 378% quarter was price, not volume *(sent=0.0)*
<!-- STAGE5_END -->
