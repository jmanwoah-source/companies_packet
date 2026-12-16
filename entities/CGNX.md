---
ticker: CGNX
name: "Cognex Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 40.89
quant_composite_score: 70.45
market_cap: 7873355280.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NO_DATA"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "UNKNOWN"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -4.01
s5_sv_pct: 47.34
s5_dtc: 3.15
s5_pc_vol: 3.847
s5_em_5d_pct: 6.87
s5_div: null
s5_wc_mat: 0.996
s5_updated: "2026-12-16"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- signal/filing_risk
- signal/sympathy_lag
wiki_state_hash: a965721cbc7143307e5c69eb2c8afc0619b004ff84e0cb4d0d547ca5ed49bb06
---

# Cognex Corporation (CGNX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 40.89 / 70.45 |
| Market Cap | $7.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 46.76 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / UNKNOWN |
| Bull / Bear Edge | 0.671 / 0.301 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NO_DATA |
| IV 45d / RV 20d / Vol Ratio | N/A / N/A / N/A |
| Primary 0.45d Spread / OI / DTE | N/A / N/A / N/A |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | N/A / N/A |
| Risk Note |  | convexity_gate: no quoted contracts in 0.38-0.55 call delta band |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.09%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 5466 chars / No |
| Primary Risk | No material bull traps found. Strong balance sheet, no customer concentration, no inventory stall, no dilution or non-binding LOIs. |
| Tribunal Summary | Clean CALL setup. Fortress balance sheet (AltmanZ 10.5) and strong fundamentals (Piotroski 7/9) support thesis. No customer concentration, inventory stall, or dilution risks identified in the 10-K excerpt. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[ZBRA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -4.01 | 47.34% | 3.15 | 3.8467 | 6.87% | None | 0.996 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[ZBRA]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $68.30 was 49% above CGNX's recorded price of $45.80 (20 analysts)
- **[medium] `sentiment_price_divergence`:** CGNX sentiment reads bullish (0.67) while the share price fell 2.1% on Dec 14
- **[medium] `price_sentiment_divergence`:** CGNX price down 2.1% with significantly lower volume (0 vs 1.74M average, 0.0x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.996)
- [MODIFIED] ITEM 1A. RISK FACTORS For a list of factors that could affect the Company’s business, results of operations, and financial condition, see the risk factors discussion provided in Part I—Item 1A of the 
<!-- STAGE5_END -->
