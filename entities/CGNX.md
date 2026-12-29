---
ticker: CGNX
name: "Cognex Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 24.18
quant_composite_score: 62.09
market_cap: 8213478840.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 9.54
s5_sv_pct: 49.69
s5_dtc: 3.15
s5_pc_vol: 1.736
s5_em_5d_pct: 6.05
s5_div: 0.63
s5_wc_mat: 0.996
s5_updated: "2026-12-29"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/filing_risk
wiki_state_hash: 56e7c6c2ee85b797f0cac2db9906bdfa9b2faf258ef568df140bfaad5f78dd15
---

# Cognex Corporation (CGNX)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 24.18 / 62.09 |
| Market Cap | $8.21B (Sweet Spot $2B-$80B: Yes) |
| Price | 48.78 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.455 / 0.245 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.5544 / 0.4114 / 1.348 |
| Primary 0.45d Spread / OI / DTE | 66.67% / 112 / 52 |
| 25d Skew Norm / 5d Delta | 0.1221 / 0.1190 |
| 25d Call Wing (Spread / OI) | 160.00% / 260.0 |
| 25d Put Wing (Spread / OI) | 100.99% / 350.0 |
| Risk Note |  | convexity_gate: spread 66.7% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-10 (days: 43, tag: CLEAN_WINDOW)
- Constituent ETFs: ROBO (1.36%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 5466 chars / No |
| Primary Risk | No material bull traps found. Strong balance sheet, no customer concentration, no inventory stall, no dilution or non-binding LOIs. |
| Tribunal Summary | Clean CALL setup. Fortress balance sheet (AltmanZ 10.5) and strong fundamentals (Piotroski 7/9) support thesis. No customer concentration, inventory stall, or dilution risks identified in the 10-K excerpt. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-29)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ZBRA]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 49.69% | 3.15 | 1.7364 | 6.05% | 0.63 | 0.996 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $68.75 was 39% above CGNX's recorded price of $49.18 (20 analysts)
- **[high] `volume_drop_anomaly`:** CGNX shows unusual volume drop: 693.46K vs 2.20M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `price_sentiment_divergence`:** CGNX price down 3.2% with lower than average volume (1.76M vs 2.33M average, 0.8x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.996)
- [MODIFIED] ITEM 1A. RISK FACTORS For a list of factors that could affect the Company’s business, results of operations, and financial condition, see the risk factors discussion provided in Part I—Item 1A of the 
<!-- STAGE5_END -->
