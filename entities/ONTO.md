---
ticker: ONTO
name: "Onto Innovation Inc."
pillar: NEXTGEN_COMPUTE
tier: NEUTRAL
net_score: -43.4
quant_composite_score: 28.3
market_cap: 8281503096.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "NEUTRAL"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -29.0
s5_sv_pct: 33.92
s5_dtc: 3.75
s5_pc_vol: 2.597
s5_em_5d_pct: 9.55
s5_div: null
s5_wc_mat: 0.0
s5_updated: "2026-12-30"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/mid
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
wiki_state_hash: 907df737696814fbb8b463b4575d61352dca6e08cd3c28441b5126da338aa0fe
---

# Onto Innovation Inc. (ONTO)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -43.40 / 28.30 |
| Market Cap | $8.28B (Sweet Spot $2B-$80B: Yes) |
| Price | 168.72 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.329 / 0.724 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / NEUTRAL |
| IV 45d / RV 20d / Vol Ratio | 0.7535 / 0.7781 / 0.968 |
| Primary 0.45d Spread / OI / DTE | 22.53% / 10 / 51 |
| 25d Skew Norm / 5d Delta | 0.1602 / 0.1381 |
| 25d Call Wing (Spread / OI) | 49.06% / 16.0 |
| 25d Put Wing (Spread / OI) | 33.14% / 0.0 |
| Risk Note |  | convexity_gate: spread 22.5%; OI 10 < 100 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-18 (days: 50, tag: CLEAN_WINDOW)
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
## Stage 5: Live Signal Telemetry (2026-12-30)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[CAMT]], [[KLAC]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -29.0 | 33.92% | 3.75 | 2.5971 | 9.55% | None | 0.0 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $319.00 was 90% above ONTO's recorded price of $167.19 (12 analysts)
- **[medium] `price_sentiment_divergence`:** ONTO price down 4.5% with significantly lower volume (0 vs 820.11K average, 0.0x), weak move that may not be sustainable
- **[medium] `price_sentiment_divergence`:** ONTO price up 3.7% with lower than average volume (577.69K vs 797.31K average, 0.7x), weak move that may not be sustainable
<!-- STAGE5_END -->
