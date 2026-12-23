---
ticker: SEDG
name: "SolarEdge Technologies, Inc."
pillar: ENERGY_MATERIALS
tier: NEUTRAL
net_score: -65.13
quant_composite_score: 17.44
market_cap: 1351591352.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_ENERGY_MATERIALS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.54
s5_sv_pct: 56.91
s5_dtc: 3.15
s5_pc_vol: 0.464
s5_em_5d_pct: 9.76
s5_div: 0.123
s5_wc_mat: 0.722
s5_updated: "2026-12-23"
tags:
- pillar/energy_materials
- etf/grid
- mcap/small
- tier/neutral
- gate/note_low_liq
- signal/filing_risk
wiki_state_hash: b891c522fa897486f58cb563b81c5221a1c80f3c7b487046a571f301adf1803a
---

# SolarEdge Technologies, Inc. (SEDG)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_ENERGY_MATERIALS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -65.13 / 17.44 |
| Market Cap | $1.35B (Sweet Spot $2B-$80B: No) |
| Price | 21.83 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.109 / 0.770 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.8025 / 0.6592 / 1.217 |
| Primary 0.45d Spread / OI / DTE | 50.00% / 45 / 58 |
| 25d Skew Norm / 5d Delta | -0.0194 / -0.0448 |
| 25d Call Wing (Spread / OI) | 78.95% / 215.0 |
| 25d Put Wing (Spread / OI) | 52.96% / 501.0 |
| Risk Note |  | convexity_gate: spread 50.0%; OI 45 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-17 (days: 56, tag: CLEAN_WINDOW)
- Constituent ETFs: GRID (0.15%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-22 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 10% / +5.0 |
| 10-K Corpus / Degraded | 14747 chars / No |
| WIP Inventory Stall | Yes — Flagged |
| Primary Risk | No fortress balance sheet (AltmanZ 0.40). Management explicitly de-emphasizes markets and writes down channel inventory, confirming fragility rather than a rebound floor. |
| Tribunal Summary | SolarEdge exhibits severe financial distress (AltmanZ 0.40) and operational headwinds. Management admits to exiting underperforming markets and taking a $50M hit on channel inventory, indicating weak demand and liquidity pressure. No evidence of a turnaround inflection or fortress cash position to support a short squeeze. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-23)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_FILING_RISK]]
- **Sympathy Peers:** [[ENPH]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 56.91% | 3.15 | 0.4644 | 9.76% | 0.123 | 0.722 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $27.78 was 33% above SEDG's recorded price of $20.88 (18 analysts)
- **[medium] `price_sentiment_divergence`:** SEDG price down 3.2% with significantly lower volume (0 vs 2.39M average, 0.0x), weak move that may not be sustainable
- **[high] `mentions_3std_deviation`:** SEDG Mentions is significantly above, 4.2 standard deviations above baseline (current: 17.00, baseline: 4.33)

### SEC Item 1A Risk Diff (10-Q 2026-11-05, mat=0.722)
- [MODIFIED] In addition to the other information set forth in this report, you should carefully consider the risks set forth below and the risk factors as described in Part I, Item 1A, “Risk Factors”, in our Annu
- [MODIFIED] In particular, following the U.S. Supreme Court’s ruling, the U.S. Administration imposed a temporary 10% import surcharge under Section 122 of the Trade Act of 1974 (“Section 122”) on substantially a
<!-- STAGE5_END -->
