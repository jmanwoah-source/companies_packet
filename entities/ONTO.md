---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -5.86
quant_composite_score: 47.07
market_cap: 8281503096.0
execution_sweet_spot: true
options_gate: "NOTE_CONVEXITY"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "THIN_RISK"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -13.56
s5_sv_pct: 45.73
s5_dtc: 3.75
s5_pc_vol: 0.781
s5_em_5d_pct: 9.55
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-31"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_convexity
- liquidity/thin_risk
wiki_state_hash: 49445f416447df8de1cf0540dde74d41e07ddc4b26bf94eaf14f580c805c0787
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -5.86 / 47.07 |
| Market Cap | $8.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 168.72 |
| Options Gate / Structure | NOTE_CONVEXITY / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | THIN_RISK / THIN_SHORT_WING |
| Bull / Bear Edge | 0.467 / 0.517 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_CONVEXITY / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7309 / 0.7588 / 0.963 |
| Primary 0.45d Spread / OI / DTE | 18.05% / 1 / 50 |
| 25d Skew Norm / 5d Delta | 0.1442 / N/A |
| 25d Call Wing (Spread / OI) | 40.00% / 16.0 |
| 25d Put Wing (Spread / OI) | 28.22% / 1.0 |
| Risk Note |  | convexity_gate: OI 1 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 49, tag: CLEAN_WINDOW)
- Constituent ETFs: QTUM (1.04%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-07T02:09Z / NONE |
| Triage / Kill Risk / Score Adj | N/A / 45% / N/A |
| 10-K Corpus / Degraded | 14000 chars / No |
| Customer Concentration | 25.0% |
| Primary Risk | Structural margin erosion (gross margin down 250bps to 49.7%) driven by inventory write-downs and restructuring, combined with China export control headwinds, threatens the high-margin profile despite low dilution (Rule a not applicable as psfv_carveout is false). |
| Tribunal Summary | Onto Innovation is experiencing a clear margin compression event, with gross margins falling from 52.2% to 49.7% due to excess inventory write-downs and restructuring costs, signaling operational inefficiency or demand softness in key segments. While revenue grew slightly (2%), the quality of earnings is deteriorating, with net income dropping significantly from $201M to $136M. The company faces structural headwinds from U.S. export controls reducing China sales, a key market for semiconductor equipment. Although dilution is minimal (1% YoY), the combination of margin erosion, China exposure,  |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-31)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CAMT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -13.56 | 45.73% | 3.75 | 0.7809 | 9.55% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $319.00 was 89% above ONTO's recorded price of $168.72 (12 analysts)
- **[medium] `sentiment_price_divergence`:** ONTO sentiment reads bearish (-1.00) while the share price rose 0.9% on Dec 30
- **[medium] `price_sentiment_divergence`:** ONTO price down 4.5% with significantly lower volume (0 vs 820.11K average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
