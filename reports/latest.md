# Buffett Value Quant 价值投资十派模拟盘

- Updated (UTC): 2026-12-31T18:57:51+00:00 | Runs: 40 | Inception: 2026-12-21T18:36:31.721284+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **14 期权买Put做空方向 Options Long Put $2,000 $2,029.80**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,029.80 | $+29.80 | +1.49% | -0.10% | $1.92 | 0% | $1,914.92 | L0.40xput732 | 0 |
| 2 | 2 芒格 Munger 好公司合理价 | $5,031.30 | $+31.30 | +0.63% | -1.85% | $3.15 | 90% | $496.85 | BRK-B +22%, PG +22%, V +22%, MA +22% | 0 |
| 3 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,012.34 | $+12.34 | +0.62% | -0.56% | $0.99 | 0% | $2,022.62 | S0.40xcall766, L0.40xcall803 | 0 |
| 4 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,010.54 | $+10.54 | +0.53% | -0.25% | $1.88 | 0% | $2,040.26 | S0.40xput693, L0.40xput657, S0.40xcall766, L0.40xcall803 | 0 |
| 5 | 9 约翰·内夫 Neff 低估值成长代理 | $5,015.05 | $+15.05 | +0.30% | -1.75% | $3.15 | 90% | $496.85 | BRK-B +15%, KO +15%, AAPL +15%, PG +15%, V +15%, MA +15% | 0 |
| 6 | 5 皮奥特罗斯基 Piotroski 质量筛选代理 | $5,006.51 | $+6.51 | +0.13% | -2.00% | $10.76 | 90% | $474.17 | BRK-B +18%, KO +18%, PG +18%, V +18%, MA +18% | 0 |
| 7 | 11 做空动量多空 价值股 Short Momentum L/S | $5,001.29 | $+1.29 | +0.03% | -0.26% | $5.25 | 90% | $4,995.57 | BRK-B +15%, MSFT -15%, JNJ -15%, V +15%, MA +15%, HD -15% | 0 |
| 8 | 3 格雷厄姆 Graham 安全边际 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 7 卡拉曼 Klarman 现金为王 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $1,997.22 | $-2.78 | -0.14% | -0.60% | $1.87 | 0% | $1,997.22 | cash | 2 |
| 11 | 10 德雷曼 Dreman 逆向投资 | $4,986.68 | $-13.32 | -0.27% | -1.66% | $16.88 | 85% | $746.72 | AAPL +20%, MSFT +16%, JNJ +21%, HD +28% | 4 |
| 12 | 12 做空趋势多空 价值股 Short Trend L/S | $4,978.16 | $-21.84 | -0.44% | -0.45% | $4.10 | 81% | $4,548.05 | BRK-B +9%, SPY -9%, AAPL -9%, MSFT -9%, JNJ -9%, PG +9%, V +9%, MA +9%, HD +9% | 0 |
| 13 | 8 施洛斯 Schloss 分散便宜货 | $4,969.37 | $-30.63 | -0.61% | -2.07% | $13.34 | 95% | $250.69 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 14 | 4 格林布拉特 Greenblatt 神奇公式代理 | $4,951.79 | $-48.21 | -0.96% | -2.26% | $7.33 | 95% | $249.86 | SPY +19%, AAPL +19%, MSFT +19%, JNJ +19%, HD +19% | 0 |
| 15 | 6 邓普顿 Templeton 极度悲观买入 | $4,947.20 | $-52.80 | -1.06% | -2.19% | $13.64 | 61% | $1,955.63 | KO +26%, HD +35% | 3 |
| 16 | 1 巴菲特 Buffett 质量折价 | $4,946.53 | $-53.47 | -1.07% | -2.42% | $7.63 | 123% | $4,117.26 | SPY +35%, MSFT -20%, JNJ -33%, HD +35% | 4 |
| 17 | 13 期权买Call趋势 Options Long Call $2,000 | $1,970.30 | $-29.70 | -1.49% | -1.52% | $8.38 | 0% | $1,970.30 | cash | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,969.36 | $-30.64 | -1.53% | -1.87% | $4.23 | 0% | $1,810.15 | L0.40xcall730, L0.40xput730 | 0 |

Prices: BRK-B 586.4800, SPY 720.7980, KO 93.3350, AAPL 336.4300, MSFT 455.0950, JNJ 256.4600, PG 172.4100, V 435.0900, MA 665.8000, HD 318.4100

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
