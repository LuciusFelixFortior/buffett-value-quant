# Buffett Value Quant 价值投资十派模拟盘

- Updated (UTC): 2026-12-30T22:54:51+00:00 | Runs: 37 | Inception: 2026-12-21T18:36:31.721284+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **2 芒格 Munger 好公司合理价 $5,089.36**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 芒格 Munger 好公司合理价 | $5,089.36 | $+89.36 | +1.79% | -0.72% | $3.15 | 90% | $496.85 | BRK-B +22%, PG +22%, V +22%, MA +22% | 0 |
| 2 | 9 约翰·内夫 Neff 低估值成长代理 | $5,067.83 | $+67.83 | +1.36% | -0.72% | $3.15 | 90% | $496.85 | BRK-B +15%, KO +15%, AAPL +15%, PG +15%, V +15%, MA +15% | 0 |
| 3 | 5 皮奥特罗斯基 Piotroski 质量筛选代理 | $5,060.46 | $+60.46 | +1.21% | -0.95% | $10.76 | 90% | $474.17 | BRK-B +18%, KO +18%, PG +18%, V +18%, MA +18% | 0 |
| 4 | 10 德雷曼 Dreman 逆向投资 | $5,047.35 | $+47.35 | +0.95% | -0.46% | $15.36 | 85% | $629.07 | MSFT +23%, JNJ +30%, HD +32% | 2 |
| 5 | 8 施洛斯 Schloss 分散便宜货 | $5,031.28 | $+31.28 | +0.63% | -0.85% | $13.34 | 95% | $250.69 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 6 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,011.46 | $+11.46 | +0.57% | -0.25% | $1.88 | 0% | $2,040.26 | S0.40xput693, L0.40xput657, S0.40xcall766, L0.40xcall803 | 0 |
| 7 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,006.26 | $+6.26 | +0.31% | -0.56% | $0.99 | 0% | $2,022.62 | S0.40xcall766, L0.40xcall803 | 0 |
| 8 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,005.20 | $+5.20 | +0.26% | -0.20% | $0.89 | 0% | $2,017.64 | S0.40xput693, L0.40xput657 | 0 |
| 9 | 1 巴菲特 Buffett 质量折价 | $5,012.38 | $+12.38 | +0.25% | -1.12% | $3.33 | 95% | $246.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 10 | 4 格林布拉特 Greenblatt 神奇公式代理 | $5,011.06 | $+11.06 | +0.22% | -1.09% | $7.33 | 95% | $249.86 | SPY +19%, AAPL +19%, MSFT +19%, JNJ +19%, HD +19% | 0 |
| 11 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,003.64 | $+3.64 | +0.18% | -0.10% | $1.92 | 0% | $1,914.92 | L0.40xput732 | 0 |
| 12 | 11 做空动量多空 价值股 Short Momentum L/S | $5,003.42 | $+3.42 | +0.07% | -0.26% | $5.25 | 90% | $4,995.63 | BRK-B +15%, MSFT -15%, JNJ -15%, V +15%, MA +15%, HD -15% | 0 |
| 13 | 6 邓普顿 Templeton 极度悲观买入 | $5,001.53 | $+1.53 | +0.03% | -1.12% | $12.10 | 85% | $694.85 | KO +16%, AAPL +14%, JNJ +19%, HD +35% | 0 |
| 14 | 3 格雷厄姆 Graham 安全边际 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 15 | 7 卡拉曼 Klarman 现金为王 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 16 | 12 做空趋势多空 价值股 Short Trend L/S | $4,989.62 | $-10.38 | -0.21% | -0.26% | $4.10 | 81% | $4,548.09 | BRK-B +9%, SPY -9%, AAPL -9%, MSFT -9%, JNJ -9%, PG +9%, V +9%, MA +9%, HD +9% | 0 |
| 17 | 13 期权买Call趋势 Options Long Call $2,000 | $1,970.30 | $-29.70 | -1.49% | -1.52% | $8.38 | 0% | $1,970.30 | cash | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,967.21 | $-32.79 | -1.64% | -1.78% | $4.23 | 0% | $1,810.15 | L0.40xcall730, L0.40xput730 | 0 |

Prices: BRK-B 591.3600, SPY 729.6100, KO 94.1100, AAPL 339.9800, MSFT 462.1700, JNJ 257.9300, PG 173.8500, V 443.1100, MA 676.5200, HD 324.4900

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
