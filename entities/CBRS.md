---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -89.74
quant_composite_score: 5.13
market_cap: 29745991373.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "OK"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -41.3
s5_sv_pct: 56.99
s5_dtc: 2.52
s5_pc_vol: 0.406
s5_em_5d_pct: 10.24
s5_div: 0.232
s5_wc_mat: 0.286
s5_updated: "2026-12-25"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: 3fc365b470eae8f66890d40b7401fbeb0ebc47251f57e787b01a4766c42b1a7d
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -89.74 / 5.13 |
| Market Cap | $29.75B (Sweet Spot $2B-$80B: Yes) |
| Price | 131.31 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / OK |
| Bull / Bear Edge | 0.049 / 1.288 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.8324 / 1.3468 / 0.618 |
| Primary 0.45d Spread / OI / DTE | 10.53% / 362 / 57 |
| 25d Skew Norm / 5d Delta | 0.0368 / 0.0059 |
| 25d Call Wing (Spread / OI) | 14.55% / 198.0 |
| 25d Put Wing (Spread / OI) | 10.53% / 195.0 |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-11 (days: 47, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (3.08%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 4081 chars / No |
| Primary Risk | High AltmanZ (5.04) indicates fortress balance sheet, creating potential for short squeeze or floor despite weak fundamentals (PiotroskiF=3). |
| Tribunal Summary | Strong balance sheet (Z=5.04) and lack of explicit guidance cuts in transcript limit bearish conviction. Risk of squeeze if AI demand narrative holds. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-25)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -41.3 | 56.99% | 2.52 | 0.4061 | 10.24% | 0.2318 | 0.286 |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[MRVL]]

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $197.29 was 50% above CBRS's recorded price of $131.31 (14 analysts)
- **[high] `volume_drop_anomaly`:** CBRS shows unusual volume drop: 2.49M vs 8.84M average (0.3x normal), indicating decreased interest or consolidation phase
- **[medium] `sentiment_price_divergence`:** CBRS sentiment reads bearish (-0.58) while the share price rose 1.9% on Dec 23

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
