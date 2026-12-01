---
ticker: CRWV
name: "CoreWeave, Inc. Class A Common Stock"
pillar: NEXTGEN_COMPUTE
tier: MIRAGE_SHORT
net_score: -86.39
quant_composite_score: 6.81
market_cap: 24552949876.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "TIGHT"
short_wing_warning: "OK"
pillar_hub: "[[HUB_NEXTGEN_COMPUTE]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 45.03
s5_sv_pct: 54.29
s5_dtc: 1.15
s5_pc_vol: 0.779
s5_em_5d_pct: 14.23
s5_div: -0.078
s5_wc_mat: null
s5_updated: "2026-12-01"
tags:
- pillar/nextgen_compute
- etf/qtum
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/mirage_short
- gate/approved
- liquidity/tight
- action/veto_squeeze
- signal/squeeze_veto
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: f18a3ddfc0b0091b2be47b2078189e688cf6798439bd0662e21afe57ac544db2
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
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | TIGHT / OK |
| Bull / Bear Edge | 0.045 / 1.157 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9376 / 1.5804 / 0.593 |
| Primary 0.45d Spread / OI / DTE | 4.55% / 3096 / 45 |
| 25d Skew Norm / 5d Delta | 0.0868 / N/A |
| 25d Call Wing (Spread / OI) | 4.78% / 2989.0 |
| 25d Put Wing (Spread / OI) | 3.61% / 7192.0 |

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
## Stage 5: Live Signal Telemetry (2026-12-01)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]] | [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[NBIS]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 45.03 | 54.29% | 1.15 | 0.7795 | 14.23% | -0.0779 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[NBIS]]

### PRO Anomalies
- **[medium] `analyst_called_it`:** CRWV rose 21.4% over the 5 sessions to Nov 30. Arvind Ramnani at Truist Securities raised its price target to $165 on Aug 24, 88 days before the move began. Of the 17 firms that published a price target on CRWV in the 90 days before the move, 3 had revised upward, 12 had revised downward and 2 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $114.45 sits 138% above current price $47.96 for CRWV (38 analysts)
- **[medium] `sentiment_price_divergence`:** CRWV sentiment reads bearish (-0.10) while the share price rose 3.7% on Nov 27

### SEC Item 1A Risk Diff (10-Q 2026-11-12, mat=0.704)
- [MODIFIED] A description of the risks and uncertainties associated with our business is set forth below. You should carefully consider the risks and uncertainties described below, together with the other informa
- [ADDED] •Our operations require substantial and growing capital expenditures, and we will require additional capital to fund our business and support our growth, and any inability to generate or obtain such c

### Active Narratives
- CoreWeave Seeks $4.3 Billion Six-Year Loan to Fund GPUs for Meta Contract *(sent=0.38461538461538464)*
- CoreWeave Prepares $4.5B GPU-Backed Loan Tied to Meta Contract *(sent=-0.05263157894736842)*
<!-- STAGE5_END -->
