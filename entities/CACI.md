---
ticker: CACI
name: "CACI International Inc"
pillar: DEFENSE
tier: NEUTRAL
net_score: 29.49
quant_composite_score: 64.75
market_cap: 15849674126.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_DEFENSE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 9.54
s5_sv_pct: 59.6
s5_dtc: 7.03
s5_pc_vol: 0.191
s5_em_5d_pct: 5.5
s5_div: -0.021
s5_wc_mat: null
s5_updated: "2026-12-10"
tags:
- pillar/defense
- etf/jedi
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- signal/sympathy_lag
wiki_state_hash: 7de229d03f59f4502bc92f10ed4c662bc0f625e7843055574b1fd35b7cfdcfd3
---

# CACI International Inc (CACI)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_DEFENSE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | 29.49 / 64.75 |
| Market Cap | $15.85B (Sweet Spot $2B-$80B: Yes) |
| Price | 713.57 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.608 / 0.349 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.3884 / 0.3742 / 1.038 |
| Primary 0.45d Spread / OI / DTE | 21.92% / 6 / 36 |
| 25d Skew Norm / 5d Delta | -0.0471 / N/A |
| 25d Call Wing (Spread / OI) | 48.39% / 21.0 |
| 25d Put Wing (Spread / OI) | 52.96% / 0.0 |
| Risk Note |  | convexity_gate: spread 21.9%; OI 6 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-01-20 (days: 41, tag: CLEAN_WINDOW)
- Constituent ETFs: JEDI (1.30%)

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
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[LDOS]], [[TLS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 9.54 | 59.6% | 7.03 | 0.1912 | 5.5% | -0.0205 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[LDOS]]

### PRO Anomalies
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CACI surged to 455% of volume, well above its 20-day avg of 27%
- **[medium] `sentiment_price_divergence`:** CACI sentiment reads bullish (0.67) while the share price fell 1.1% on Dec 9
- **[medium] `sentiment_price_divergence`:** CACI sentiment reads bullish (0.60) while the share price fell 0.5% on Dec 8
<!-- STAGE5_END -->
