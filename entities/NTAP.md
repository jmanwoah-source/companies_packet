---
ticker: NTAP
name: "NetApp, Inc."
pillar: AI_INFRA
tier: NEUTRAL
net_score: 5.93
quant_composite_score: 52.97
market_cap: 40297335448.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "SINGLE_LEG_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 15.97
s5_sv_pct: 71.91
s5_dtc: 3.78
s5_pc_vol: 0.299
s5_em_5d_pct: 6.39
s5_div: -0.184
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/ai_infra
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 4a0a762b04e697834f8eea5d92d4da3ca5046ea03e27d52dd33b64e3a288f392
---

# NetApp, Inc. (NTAP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 5.93 / 52.97 |
| Market Cap | $40.30B (Sweet Spot $2B-$80B: Yes) |
| Price | 206.18 |
| Options Gate / Structure | NOTE_CONVEXITY / SINGLE_LEG_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.601 / 0.551 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.4797 / 0.5550 / 0.864 |
| Primary 0.45d Spread / OI / DTE | 14.16% / 40 / 50 |
| 25d Skew Norm / 5d Delta | 0.0782 / N/A |
| 25d Call Wing (Spread / OI) | 34.86% / 73.0 |
| 25d Put Wing (Spread / OI) | 52.99% / 25.0 |
| Risk Note |  | convexity_gate: OI 40 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-25 (days: 56, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[DELL]], [[NTNX]], [[P]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 15.97 | 71.91% | 3.78 | 0.2988 | 6.39% | -0.1837 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** NTAP price up 2.2% with lower than average volume (1.27M vs 1.65M average, 0.8x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** NTAP price down 2.6% with lower than average volume (954.18K vs 1.70M average, 0.6x), weak move that may not be sustainable
- **[medium] `volume_drop_anomaly`:** NTAP shows unusual volume drop: 687.32K vs 1.81M average (0.4x normal), indicating decreased interest or consolidation phase
<!-- STAGE5_END -->
