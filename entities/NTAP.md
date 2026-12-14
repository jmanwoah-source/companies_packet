---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 21.26
quant_composite_score: 60.63
market_cap: 32078774212.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 13.56
s5_sv_pct: 65.73
s5_dtc: 4.35
s5_pc_vol: 0.285
s5_em_5d_pct: 7.63
s5_div: -0.463
s5_wc_mat: 0.0
s5_updated: "2026-12-14"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: eff28308016de9985ad1e2dbd04a623b7262941f85e40768db60ffb61d1a0f93
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 21.26 / 60.63 |
| Market Cap | $32.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 164.13 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.709 / 0.525 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.5269 / 0.6927 / 0.761 |
| Primary 0.45d Spread / OI / DTE | 17.07% / 161 / 32 |
| 25d Skew Norm / 5d Delta | 0.1101 / -0.0187 |
| 25d Call Wing (Spread / OI) | 53.33% / 648.0 |
| 25d Put Wing (Spread / OI) | 24.39% / 102.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -13, tag: POST_EARNINGS_DRIFT)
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
## Stage 5: Live Signal Telemetry (2026-12-14)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 13.56 | 65.73% | 4.35 | 0.2848 | 7.63% | -0.4625 | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $205.80 was 25% above NTAP's recorded price of $164.13 (15 analysts)
- **[medium] `price_sentiment_divergence`:** NTAP price down 4.5% with significantly lower volume (0 vs 2.35M average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** NTAP sentiment reads bullish (0.67) while the share price fell 4.5% on Dec 9
<!-- STAGE5_END -->
