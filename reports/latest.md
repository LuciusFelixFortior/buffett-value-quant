# Buffett Value Quant 价值投资十派模拟盘

- Updated (UTC): 2026-12-25T00:49:17+00:00 | Runs: 14 | Inception: 2026-12-21T18:36:31.721284+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **2 芒格 Munger 好公司合理价 $5,126.13**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 芒格 Munger 好公司合理价 | $5,126.13 | $+126.13 | +2.52% | -0.11% | $3.15 | 90% | $496.85 | BRK-B +22%, PG +22%, V +22%, MA +22% | 0 |
| 2 | 5 皮奥特罗斯基 Piotroski 质量筛选代理 | $5,108.81 | $+108.81 | +2.18% | -0.09% | $9.49 | 90% | $489.29 | BRK-B +18%, PG +18%, V +18%, MA +18%, HD +18% | 0 |
| 3 | 9 约翰·内夫 Neff 低估值成长代理 | $5,104.52 | $+104.52 | +2.09% | -0.07% | $3.15 | 90% | $496.85 | BRK-B +15%, KO +15%, AAPL +15%, PG +15%, V +15%, MA +15% | 0 |
| 4 | 8 施洛斯 Schloss 分散便宜货 | $5,074.16 | $+74.16 | +1.48% | -0.11% | $11.66 | 95% | $248.05 | SPY +32%, MSFT +32%, JNJ +32% | 0 |
| 5 | 1 巴菲特 Buffett 质量折价 | $5,069.07 | $+69.07 | +1.38% | -0.07% | $3.33 | 95% | $246.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 6 | 4 格林布拉特 Greenblatt 神奇公式代理 | $5,066.35 | $+66.35 | +1.33% | -0.10% | $5.99 | 95% | $248.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 7 | 10 德雷曼 Dreman 逆向投资 | $5,062.72 | $+62.72 | +1.25% | -0.07% | $10.66 | 35% | $3,298.95 | JNJ +35% | 0 |
| 8 | 6 邓普顿 Templeton 极度悲观买入 | $5,047.28 | $+47.28 | +0.95% | -0.06% | $7.99 | 82% | $812.96 | KO +15%, JNJ +31%, HD +35% | 0 |
| 9 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,006.35 | $+6.35 | +0.32% | -0.04% | $0.89 | 0% | $2,017.64 | S0.40xput693, L0.40xput657 | 0 |
| 10 | 18 期权买跨式 Long Straddle $2,000 | $2,002.37 | $+2.37 | +0.12% | -0.21% | $4.23 | 0% | $1,810.15 | L0.40xcall730, L0.40xput730 | 0 |
| 11 | 13 期权买Call趋势 Options Long Call $2,000 | $2,000.49 | $+0.49 | +0.02% | -0.11% | $2.26 | 0% | $1,897.90 | L0.40xcall739 | 0 |
| 12 | 3 格雷厄姆 Graham 安全边际 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 13 | 7 卡拉曼 Klarman 现金为王 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 14 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 15 | 12 做空趋势多空 价值股 Short Trend L/S | $4,996.86 | $-3.14 | -0.06% | -0.26% | $3.78 | 90% | $4,096.90 | BRK-B +9%, SPY -9%, KO +9%, AAPL -9%, MSFT -9%, JNJ -9%, PG +9%, V +9%, MA +9%, HD +9% | 0 |
| 16 | 11 做空动量多空 价值股 Short Momentum L/S | $4,996.30 | $-3.70 | -0.07% | -0.26% | $4.20 | 90% | $4,996.80 | SPY +15%, MSFT -15%, JNJ -15%, V +15%, MA +15%, HD -15% | 0 |
| 17 | 17 期权铁鹰卖方 Iron Condor $2,000 | $1,995.28 | $-4.72 | -0.24% | -0.25% | $1.88 | 0% | $2,040.26 | S0.40xput693, L0.40xput657, S0.40xcall766, L0.40xcall803 | 0 |
| 18 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,988.93 | $-11.07 | -0.55% | -0.56% | $0.99 | 0% | $2,022.62 | S0.40xcall766, L0.40xcall803 | 0 |

Prices: BRK-B 587.8400, SPY 740.2300, KO 94.0700, AAPL 345.6700, MSFT 466.6300, JNJ 257.7600, PG 176.4900, V 447.4100, MA 685.4900, HD 332.4000

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
