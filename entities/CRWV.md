---
ticker: CRWV
name: "CoreWeave, Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: MIRAGE_SHORT
net_score: -86.39
quant_composite_score: 6.81
market_cap: 24552949876.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 64.29
s5_sv_pct: 53.48
s5_dtc: 1.15
s5_pc_vol: 1.168
s5_em_5d_pct: 13.47
s5_div: -0.013
s5_wc_mat: null
s5_updated: "2026-12-03"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
wiki_state_hash: 3057150b80685c2b5228d41c3f4bee042182b70a95e84d09b01f23d2423009ef
---

# CoreWeave, Inc. Class A Common Stock (CRWV)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_NEXTGEN_COMPUTE]] |
| Tier | MIRAGE_SHORT |
| Net Score / Quant Composite | -86.39 / 6.81 |
| Market Cap | $24.55B (Sweet Spot $2B-$80B: Yes) |
| Price | 44.15 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.045 / 1.157 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9754 / 1.5485 / 0.630 |
| Primary 0.45d Spread / OI / DTE | 62.86% / 0 / 50 |
| 25d Skew Norm / 5d Delta | N/A / N/A |
| 25d Call Wing (Spread / OI) | N/A / N/A |
| 25d Put Wing (Spread / OI) | 52.43% / 0.0 |
| Risk Note |  | convexity_gate: spread 62.9%; OI 0 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: QTUM (0.67%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 75% / -10.0 |
| 10-K Corpus / Degraded | 13949 chars / No |
| Primary Risk | Massive $133B backlog and sold-out capacity through 2027 create a fundamental floor. High growth offsets distress metrics, making a 20-30% drop unlikely despite low AltmanZ. |
| Tribunal Summary | Despite AltmanZ 0.03 indicating distress, the company has $133B backlog, 168% YoY revenue growth, and is sold out through 2027. The PUT thesis is invalidated by overwhelming demand and pricing power, creating a severe bear-trap risk for short sellers. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-03)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[NBIS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 64.29 | 53.48% | 1.15 | 1.168 | 13.47% | -0.0132 | None |

### PRO Anomalies
- **[medium] `analyst_called_it`:** CRWV rose 22.3% over the 5 sessions to Dec 2. Northland Securities raised its price target to $200 on Oct 7, 48 days before the move began. Of the 16 firms that published a price target on CRWV in the 90 days before the move, 2 had revised upward, 12 had revised downward and 2 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $112.67 sat 116% above CRWV's price of $52.11 when this signal was computed (39 analysts)
- **[medium] `price_sentiment_divergence`:** CRWV price up 2.1% with lower than average volume (44.46M vs 68.58M average, 0.6x), weak move that may not be sustainable

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.704)
- [MODIFIED] A description of the risks and uncertainties associated with our business is set forth below. You should carefully consider the risks and uncertainties described below, together with the other informa
- [ADDED] •Our operations require substantial and growing capital expenditures, and we will require additional capital to fund our business and support our growth, and any inability to generate or obtain such c

### Active Narratives
- CoreWeave Seeks $4.3 Billion Six-Year Loan to Fund GPUs for Meta Contract *(sent=0.38461538461538464)*
- CoreWeave Prepares $4.5B GPU-Backed Loan Tied to Meta Contract *(sent=-0.05263157894736842)*
<!-- STAGE5_END -->
