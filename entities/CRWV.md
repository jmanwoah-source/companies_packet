---
ticker: CRWV
name: "CoreWeave, Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: MIRAGE_SHORT
net_score: -83.19
quant_composite_score: 8.41
market_cap: 26660665866.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 3.49
s5_sv_pct: 60.72
s5_dtc: 1.15
s5_pc_vol: 1.164
s5_em_5d_pct: 14.3
s5_div: 0.081
s5_wc_mat: null
s5_updated: "2026-12-07"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- signal/skew_extreme
wiki_state_hash: 8464d9cf16e69baa427d2826318983b0bd2ae970137f6236a25dbbddceaf046f
---

# CoreWeave, Inc. Class A Common Stock (CRWV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -83.19 / 8.41 |
| Market Cap | $26.66B (Sweet Spot $2B-$80B: Yes) |
| Price | 47.94 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.058 / 1.073 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 1.0562 / 1.5584 / 0.678 |
| Primary 0.45d Spread / OI / DTE | 36.17% / 0 / 46 |
| 25d Skew Norm / 5d Delta | 0.1327 / 0.0459 |
| 25d Call Wing (Spread / OI) | 47.22% / 0.0 |
| 25d Put Wing (Spread / OI) | 10.32% / 5.0 |
| Risk Note |  | convexity_gate: spread 36.2%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.75%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-05 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 85% / -15.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Severe fundamental turnaround: AltmanZ 0.04 is likely a reporting artifact or temporary due to massive growth phase; actual metrics show fortress demand, $133B backlog, and rising margins. High squeeze risk. |
| Tribunal Summary | PUT thesis is fundamentally broken. Despite low AltmanZ, the 10-K and transcript reveal a hyper-growth monopoly with $133B backlog, rising margins, and sold-out capacity through 2027. This is a classic short-squeeze setup, not a distress play. The 'distress' metrics are misleading for a high-growth infra provider. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-07)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[NBIS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 3.49 | 60.72% | 1.15 | 1.1641 | 14.3% | 0.0814 | None |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** CRWV sentiment reads bullish (0.07) while the share price fell 4.2% on Dec 6
- **[medium] `analyst_target_divergence`:** Analyst mean target $111.23 was 132% above CRWV's recorded price of $47.94 (40 analysts)
- **[medium] `price_sentiment_divergence`:** CRWV price up 4.8% with lower than average volume (46.58M vs 64.19M average, 0.7x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.704)
- [MODIFIED] A description of the risks and uncertainties associated with our business is set forth below. You should carefully consider the risks and uncertainties described below, together with the other informa
- [ADDED] •Our operations require substantial and growing capital expenditures, and we will require additional capital to fund our business and support our growth, and any inability to generate or obtain such c

### Active Narratives
- CoreWeave Prices $3 Billion Stock-and-Warrant Offering at $60 as Jane Street Takes the Deal *(sent=0.13333333333333333)*
- OpenAI revenue stalls at $50 billion, sparking broad AI‑chip sell‑off *(sent=-0.75)*
<!-- STAGE5_END -->
