---
ticker: CBRS
name: "Cerebras Systems Inc."
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -92.61
quant_composite_score: 3.69
market_cap: 23867471259.0
execution_sweet_spot: true
options_gate: "APPROVED"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: "NORMAL"
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "MONITOR"
s5_d30: -26.34
s5_sv_pct: 55.63
s5_dtc: 2.13
s5_pc_vol: 0.669
s5_em_5d_pct: 13.61
s5_div: 0.042
s5_wc_mat: 0.286
s5_updated: "2026-12-10"
tags:
- pillar/semi_subsystems
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/approved
- liquidity/normal
- signal/skew_extreme
wiki_state_hash: 2b8d179b26bd4095a283087084c6598ab09879961dc6c43966cf8ba1bae71766
---

# Cerebras Systems Inc. (CBRS)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -92.61 / 3.69 |
| Market Cap | $23.87B (Sweet Spot $2B-$80B: Yes) |
| Price | 105.36 |
| Options Gate / Structure | APPROVED / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | NORMAL / THIN_SHORT_WING |
| Bull / Bear Edge | 0.011 / 1.397 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | APPROVED / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.9894 / 1.5129 / 0.654 |
| Primary 0.45d Spread / OI / DTE | 9.26% / 468 / 36 |
| 25d Skew Norm / 5d Delta | 0.0657 / 0.0287 |
| 25d Call Wing (Spread / OI) | 27.16% / 1590.0 |
| 25d Put Wing (Spread / OI) | 12.39% / 833.0 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: XSD (1.85%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-11-28 / PUT |
| Triage / Kill Risk / Score Adj | PASS / 35% / -5.0 |
| 10-K Corpus / Degraded | 4081 chars / No |
| Primary Risk | High AltmanZ (5.04) indicates fortress balance sheet, creating potential for short squeeze or floor despite weak fundamentals (PiotroskiF=3). |
| Tribunal Summary | Strong balance sheet (Z=5.04) and lack of explicit guidance cuts in transcript limit bearish conviction. Risk of squeeze if AI demand narrative holds. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-10)
- **Action:** `MONITOR` | **Signal Hubs:** None
- **Sympathy Peers:** [[MRVL]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| -26.34 | 55.63% | 2.13 | 0.6688 | 13.61% | 0.0422 | 0.286 |

### PRO Anomalies
- **[medium] `sentiment_price_divergence`:** CBRS sentiment reads bullish (0.67) while the share price fell 1.5% on Dec 9
- **[medium] `analyst_target_divergence`:** Analyst mean target $200.92 was 89% above CBRS's recorded price of $106.02 (13 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on CBRS surged to 153% of volume, well above its 20-day avg of 20%

### Active Narratives
- Nvidia and Cerebras Strike Multiyear Inference Pact; Nemotron 4 Open Models Due Early 2027 *(sent=0.8113207547169812)*
- Cerebras Posts First Positive Core Earnings, Beats Q3 Estimates and Raises Outlook; Shares Jump *(sent=0.5277777777777778)*
<!-- STAGE5_END -->
