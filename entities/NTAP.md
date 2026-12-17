---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: -13.41
quant_composite_score: 43.3
market_cap: 32078774212.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 20.11
s5_sv_pct: 60.31
s5_dtc: 4.35
s5_pc_vol: 0.71
s5_em_5d_pct: 7.22
s5_div: -0.369
s5_wc_mat: 0.0
s5_updated: "2026-12-17"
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
wiki_state_hash: 2a73cef255f9ba51b712e067f5356b0feae7984ff0f09e1756e117b01592db7d
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -13.41 / 43.30 |
| Market Cap | $32.08B (Sweet Spot $2B-$80B: Yes) |
| Price | 164.13 |
| Options Gate / Structure | APPROVED / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.505 / 0.620 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4831 / 0.7106 / 0.680 |
| Primary 0.45d Spread / OI / DTE | 18.35% / 447 / 29 |
| 25d Skew Norm / 5d Delta | 0.0967 / 0.0880 |
| 25d Call Wing (Spread / OI) | 83.69% / 1064.0 |
| 25d Put Wing (Spread / OI) | 47.62% / 93.0 |

## Catalyst & Constituent ETFs

- Earnings: 2026-12-01 (days: -16, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-17)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 20.11 | 60.31% | 4.35 | 0.7097 | 7.22% | -0.3692 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** NTAP price up 4.7% with lower than average volume (1.64M vs 2.19M average, 0.8x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** NTAP price up 2.9% with lower than average volume (1.49M vs 2.20M average, 0.7x), weak move that may not be sustainable
- **[medium] `analyst_target_divergence`:** Analyst mean target $205.80 was 25% above NTAP's recorded price of $164.13 (15 analysts)
<!-- STAGE5_END -->
