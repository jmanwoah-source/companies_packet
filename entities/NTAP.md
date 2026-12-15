---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 26.68
quant_composite_score: 63.34
market_cap: 32078774212.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 18.05
s5_sv_pct: 53.64
s5_dtc: 4.35
s5_pc_vol: 1.221
s5_em_5d_pct: 7.36
s5_div: -0.413
s5_wc_mat: 0.0
s5_updated: "2026-12-15"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: b47e5584573de047539202b6c87ba3c4dff7780b4c383878158bcbe0cb5baafa
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 26.68 / 63.34 |
| Market Cap | $32.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 164.13 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.792 / 0.560 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4997 / 0.6898 / 0.724 |
| Primary 0.45d Spread / OI / DTE | 41.56% / 163 / 31 |
| 25d Skew Norm / 5d Delta | 0.0863 / 0.0434 |
| 25d Call Wing (Spread / OI) | 74.45% / 449.0 |
| 25d Put Wing (Spread / OI) | 65.17% / 57.0 |
| Risk Note |  | convexity_gate: spread 41.6% |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -14, tag: POST_EARNINGS_DRIFT)
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-01T06:13Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 45% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 10.0% |
| Primary Risk | Supply chain constraints and inflationary pressures on memory components are eroding gross margins and threatening the ability to meet customer demand, creating a structural headwind to revenue growth and profitability. |
| Tribunal Summary | NetApp is facing a direct margin squeeze from rising memory and component costs, which management admits has already impacted gross margins and is expected to persist. While the company has raised prices, the lag in customer acceptance and the tight supply environment for specific products create a risk of lost revenue if demand cannot be met. The lack of disclosed customer concentration suggests a diversified base, but the operational friction from supply chain issues poses a significant threat to the execution of the long thesis. The negative share count growth is a positive signal, but it d |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-15)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 18.05 | 53.64% | 4.35 | 1.2209 | 7.36% | -0.4129 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $205.80 was 25% above NTAP's recorded price of $164.13 (15 analysts)
- **[medium] `price_sentiment_divergence`:** NTAP price down 4.5% with significantly lower volume (0 vs 2.35M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** NTAP sentiment reads bullish (0.67) while the share price fell 4.5% on Dec 9
<!-- STAGE5_END -->
