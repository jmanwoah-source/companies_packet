---
ticker: JBTM
name: "JBT Marel Corporation"
pillar: PHYSICAL_AI_ROBOTICS
tier: NEUTRAL
net_score: 42.77
quant_composite_score: 71.38
market_cap: 6291775722.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "RICH_VOL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_PHYSICAL_AI_ROBOTICS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 4.01
s5_sv_pct: 82.72
s5_dtc: 11.33
s5_pc_vol: null
s5_em_5d_pct: 4.54
s5_div: 0.467
s5_wc_mat: 0.0
s5_updated: "2026-12-16"
tags:
- pillar/physical_ai_robotics
- etf/robo
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 7e8ad538b41ce1130dc72d98ff29b67e42e41a651274c2d4d9033b3ed24d74f9
---

# JBT Marel Corporation (JBTM)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_PHYSICAL_AI_ROBOTICS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 42.77 / 71.38 |
| Market Cap | $6.29B (Sweet Spot $2B-$80B: Yes) |
| Price | 123.18 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.574 / 0.186 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / RICH_VOL |
| IV 45d / RV 20d / Vol Ratio | 0.2852 / 0.2350 / 1.214 |
| Primary 0.45d Spread / OI / DTE | 65.09% / 3 / 30 |
| 25d Skew Norm / 5d Delta | 0.0393 / 0.1789 |
| 25d Call Wing (Spread / OI) | 177.78% / 202.0 |
| 25d Put Wing (Spread / OI) | 132.20% / 5.0 |
| Risk Note |  | convexity_gate: spread 65.1%; OI 3 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: ROBO (1.71%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 35% / -2.0 |
| 10-K Corpus / Degraded | 13146 chars / No |
| Primary Risk | CPG revenue decline and supply chain synergy delays due to tariffs/logistics distract from core Protein growth. Thin short wing increases theta risk. |
| Tribunal Summary | Thesis relies on 2028 margin target, but near-term CPG weakness and tariff-driven supply chain distractions create execution risk. Low liquidity and thin short wing amplify downside if guidance slips. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-16)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** None

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 4.01 | 82.72% | 11.33 | None | 4.54% | 0.4667 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $160.13 was 29% above JBTM's recorded price of $123.68 (8 analysts)
- **[medium] `sentiment_price_divergence`:** JBTM sentiment reads bullish (0.50) while the share price fell 1.7% on Dec 10
- **[medium] `short_volume_ratio_spike`:** Short selling pressure on JBTM surged to 36% of volume, well above its 20-day avg of 22%

### Active Narratives
- Several Companies Experience Changes in Benchmark Index Membership *(sent=-0.01818181818181818)*
<!-- STAGE5_END -->
