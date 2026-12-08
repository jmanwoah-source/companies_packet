---
ticker: MCHP
name: "Microchip Technology Incorporated"
pillar: SEMI_SUBSYSTEMS
tier: NEUTRAL
net_score: -85.11
quant_composite_score: 7.44
market_cap: 34013976688.0
execution_sweet_spot: true
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_SEMI_SUBSYSTEMS]]"
related_links: []
s5_action: "VETO_SQUEEZE"
s5_d30: 24.07
s5_sv_pct: 49.05
s5_dtc: 1.83
s5_pc_vol: 0.472
s5_em_5d_pct: 8.32
s5_div: -0.202
s5_wc_mat: 0.284
s5_updated: "2026-12-08"
tags:
- pillar/semi_subsystems
- etf/dtcr
- etf/qtum
- etf/robo
- etf/smh
- etf/xsd
- mcap/large
- mcap/sweet_spot_2b_80b
- tier/neutral
- gate/note_low_liq
- action/veto_squeeze
- signal/squeeze_veto
wiki_state_hash: 25646326e7d8316e3ac1457ff45d5e74f8723dd9bb65d2646c7ffbe08a4f4b09
---

# Microchip Technology Incorporated (MCHP)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_SEMI_SUBSYSTEMS]] |
| Tier | NEUTRAL |
| Net Score / Quant Composite | -85.11 / 7.44 |
| Market Cap | $34.01B (Sweet Spot $2B-$80B: Yes) |
| Price | 62.50 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 0.113 / 1.184 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.6113 / 0.7775 / 0.786 |
| Primary 0.45d Spread / OI / DTE | 35.00% / 541 / 38 |
| 25d Skew Norm / 5d Delta | 0.0910 / 0.0515 |
| 25d Call Wing (Spread / OI) | 68.97% / 983.0 |
| 25d Put Wing (Spread / OI) | 50.00% / 2634.0 |
| Risk Note |  | convexity_gate: spread 35.0% |

## Catalyst & Constituent ETFs

- Earnings: 2027-02-04 (days: 58, tag: CLEAN_WINDOW)
- Constituent ETFs: XSD (2.59%), DTCR (1.82%), ROBO (1.35%), QTUM (1.00%), SMH (0.87%)

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-07 / PUT |
| Triage / Kill Risk / Score Adj | CAUTION / 65% / -4.0 |
| 10-K Corpus / Degraded | 15500 chars / No |
| Primary Risk | Strong balance sheet (Z=3.79) and management guidance of 'optimistic' March quarter with growing backlog create a floor. Non-recurring Q2 items masked underlying strength, reducing downside surprise risk. |
| Tribunal Summary | Fortress balance sheet (Z=3.79) and strong backlog growth contradict pure distress thesis. Management guides for sequential growth in Dec Q (ex-one-offs) and expects March Q to be stronger. High margin PCIe wins provide fundamental floor. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-08)
- **Action:** `VETO_SQUEEZE` | **Signal Hubs:** [[HUB_SIGNAL_SQUEEZE_VETO]]
- **Sympathy Peers:** [[ADI]], [[NXPI]], [[ON]], [[SLAB]], [[TXN]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 24.07 | 49.05% | 1.83 | 0.4721 | 8.32% | -0.2022 | 0.284 |

### PRO Anomalies
- **[medium] `analyst_target_divergence`:** Analyst mean target $85.08 was 40% above MCHP's recorded price of $60.56 (25 analysts)
- **[high] `short_volume_ratio_spike`:** Short selling pressure on MCHP surged to 129% of volume, well above its 20-day avg of 14%
- **[medium] `price_sentiment_divergence`:** MCHP price down 3.1% with significantly lower volume (0 vs 16.54M average, 0.0x), weak move that may not be sustainable
<!-- STAGE5_END -->
