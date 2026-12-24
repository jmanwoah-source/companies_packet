---
ticker: CACI
name: "CACI International Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 17.54
quant_composite_score: 58.77
market_cap: 16007377906.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 5.25
s5_sv_pct: 70.74
s5_dtc: 7.03
s5_pc_vol: 0.12
s5_em_5d_pct: 4.95
s5_div: 0.723
s5_wc_mat: 0.0
s5_updated: "2026-12-24"
tags:
- pillar/defense
- etf/jedi
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 424181f31bb060ed12c301903e470db7f525b3e71ec5608286b5d2a26dffb62e
---

# CACI International Inc (CACI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 17.54 / 58.77 |
| Market Cap | $16.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 720.67 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.613 / 0.463 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.4150 / 0.3645 / 1.139 |
| Primary 0.45d Spread / OI / DTE | 18.71% / 0 / 57 |
| 25d Skew Norm / 5d Delta | -0.0195 / 0.0414 |
| 25d Call Wing (Spread / OI) | 51.28% / 1.0 |
| 25d Put Wing (Spread / OI) | 31.27% / 0.0 |
| Risk Note |  | convexity_gate: OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-20 (days: 27, tag: PRE_EARNINGS_RUNUP)
- Constituent ETFs: JEDI (1.38%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-04T13:02Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 65% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 95.6% |
| Primary Risk | Extreme structural dependency on a single sovereign customer (95.6% federal) with 53.6% concentrated in the Department of War, creating a binary kill vector if budgetary reallocation or debarment occurs, which cannot be de-risked by backlog due to the lack of commercial diversification. |
| Tribunal Summary | CACI is not a diversified tech firm but a leveraged bet on the U.S. federal defense budget, with 95.6% of revenue derived from the government and over half tied to the Department of War. The 10-K explicitly flags that changes in budgetary priorities, continuing resolutions, or debarment would materially and adversely affect the business, creating a single-point-of-failure risk that no amount of backlog can mitigate if the sovereign customer shifts spending. While the GFY27 PBR proposes increased defense spending, the reliance on annual appropriations and reconciliation bills introduces signifi |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-24)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[LDOS]], [[SAIC]], [[TLS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 5.25 | 70.74% | 7.03 | 0.12 | 4.95% | 0.7233 | 0.0 |

### PRO Anomalies
- **[medium] `price_sentiment_divergence`:** CACI price down 2.6% with significantly lower volume (0 vs 234.17K average, 0.0x), weak move that may not be sustainable
- **[medium] `sentiment_price_divergence`:** CACI sentiment reads bullish (0.67) while the share price fell 1.3% on Dec 9
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CACI surged to 455% of volume, well above its 20-day avg of 27%
<!-- STAGE5_END -->
