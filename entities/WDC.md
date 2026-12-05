---
ticker: WDC
name: "Western Digital Corporation"
pillar: AI_INFRA
tier: EMERGING_EDGE
net_score: 87.29
quant_composite_score: 93.65
market_cap: 118151311720.0
execution_sweet_spot: false
options_gate: "NOTE_LOW_LIQ"
conv_flag: "CHEAP_CONVEXITY"
structure_hint: "DEBIT_SPREAD_45D"
liquidity_tier: null
short_wing_warning: "THIN_SHORT_WING"
pillar_hub: "[[HUB_AI_INFRA]]"
related_links: []
s5_action: "MONITOR"
s5_d30: 22.88
s5_sv_pct: 44.5
s5_dtc: 2.25
s5_pc_vol: 0.909
s5_em_5d_pct: 10.24
s5_div: 0.016
s5_wc_mat: null
s5_updated: "2026-12-04"
tags:
- pillar/ai_infra
- mcap/mega_corridor
- tier/emerging_edge
- gate/note_low_liq
- signal/skew_extreme
- signal/sympathy_lag
wiki_state_hash: c09796b64d0a3a2ac2fa1e09c62b0975dd9f55f542543543d985a50b7ba78688
---

# Western Digital Corporation (WDC)

## Scorecard & Execution Gate

| Metric | Value |
|---|---|
| Pillar | [[HUB_AI_INFRA]] |
| Tier | EMERGING_EDGE |
| Net Score / Quant Composite | 87.29 / 93.65 |
| Market Cap | $118.15B (Sweet Spot $2B-$80B: No) |
| Price | 315.64 |
| Options Gate / Structure | NOTE_LOW_LIQ / DEBIT_SPREAD_45D |
| Liquidity Tier / Short Wing | N/A / THIN_SHORT_WING |
| Bull / Bear Edge | 1.276 / 0.133 |

## 45-DTE Options Surface

| Field | Value |
|---|---|
| Status / Conv Flag | NOTE_LOW_LIQ / CHEAP_CONVEXITY |
| IV 45d / RV 20d / Vol Ratio | 0.7294 / 1.2464 / 0.585 |
| Primary 0.45d Spread / OI / DTE | 33.16% / 2 / 49 |
| 25d Skew Norm / 5d Delta | 0.0617 / -0.0829 |
| 25d Call Wing (Spread / OI) | 77.43% / 1.0 |
| 25d Put Wing (Spread / OI) | 50.71% / 2.0 |
| Risk Note |  | convexity_gate: spread 33.2%; OI 2 < 100 |

## Catalyst & Constituent ETFs

- Earnings: None scheduled in window
- Constituent ETFs: None

## Adversarial Red Team

| Field | Value |
|---|---|
| As-Of / Direction | 2026-12-03 / CALL |
| Triage / Kill Risk / Score Adj | PASS / 15% / +5.0 |
| 10-K Corpus / Degraded | 14777 chars / No |
| Primary Risk | No bull traps found. Strong balance sheet, expanding margins, clear HAMR catalyst timeline, and robust cash flow support CALL thesis. |
| Tribunal Summary | Thesis holds. Key risks are execution on HAMR ramp and input cost inflation (DRAM/NAND), but management has value engineering in place. Thin short wing and low liquidity are structural risks, not fundamental traps. No dilution or churn detected. |

<!-- STAGE5_START -->
## Stage 5: Live Signal Telemetry (2026-12-04)
- **Action:** `MONITOR` | **Signal Hubs:** [[HUB_SIGNAL_SYMPATHY_RADAR]]
- **Sympathy Peers:** [[SNDK]], [[STX]]

| d30 Sent | Short Vol% | DTC | P/C Vol | 5d 1σ Move | Retail-Analyst Div | SEC Mat |
|---:|---:|---:|---:|---:|---:|---:|
| 22.88 | 44.5% | 2.25 | 0.9088 | 10.24% | 0.016 | None |
- **Sympathy Lag Alert:** Trailing surging peer(s): [[SNDK]]

### PRO Anomalies
- **[medium] `analyst_called_it`:** WDC rose 21.0% over the 5 sessions to Dec 3. Wamsi Mohan at B of A Securities raised its price target to $800 on Oct 21, 35 days before the move began. Of the 14 firms that published a price target on WDC in the 90 days before the move, 9 had revised upward, 5 had revised downward and 0 left targets unchanged.
- **[medium] `analyst_target_divergence`:** Analyst mean target $571.50 was 73% above WDC's $329.78 price on Dec 4 (24 analysts)
- **[medium] `price_sentiment_divergence`:** WDC price up 2.0% with lower than average volume (4.76M vs 7.16M average, 0.7x), weak move that may not be sustainable

### Active Narratives
- Nasdaq Closes in Correction Territory With Biggest One-Day Drop Since April 2025 as Chip and AI Stocks Crater *(sent=-0.8813559322033898)*
- Micron, Sandisk and Western Digital Slide About 7% as Election and Memory-Demand Worries Hit Storage Stocks *(sent=-0.4230769230769231)*
<!-- STAGE5_END -->
