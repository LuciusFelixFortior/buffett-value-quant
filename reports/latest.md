# Buffett Value Quant 价值投资十派模拟盘

- Updated (UTC): 2026-12-29T15:04:58+00:00 | Runs: 32 | Inception: 2026-12-21T18:36:31.721284+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **2 芒格 Munger 好公司合理价 $5,113.24**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 芒格 Munger 好公司合理价 | $5,113.24 | $+113.24 | +2.26% | -0.25% | $3.15 | 90% | $496.85 | BRK-B +22%, PG +22%, V +22%, MA +22% | 0 |
| 2 | 5 皮奥特罗斯基 Piotroski 质量筛选代理 | $5,096.46 | $+96.46 | +1.93% | -0.24% | $9.49 | 90% | $489.29 | BRK-B +18%, PG +18%, V +18%, MA +18%, HD +18% | 0 |
| 3 | 9 约翰·内夫 Neff 低估值成长代理 | $5,093.97 | $+93.97 | +1.88% | -0.21% | $3.15 | 90% | $496.85 | BRK-B +15%, KO +15%, AAPL +15%, PG +15%, V +15%, MA +15% | 0 |
| 4 | 10 德雷曼 Dreman 逆向投资 | $5,057.31 | $+57.31 | +1.15% | -0.27% | $11.90 | 70% | $1,522.47 | MSFT +35%, JNJ +35% | 0 |
| 5 | 8 施洛斯 Schloss 分散便宜货 | $5,056.08 | $+56.08 | +1.12% | -0.36% | $11.66 | 95% | $248.05 | SPY +32%, MSFT +32%, JNJ +32% | 0 |
| 6 | 1 巴菲特 Buffett 质量折价 | $5,052.97 | $+52.97 | +1.06% | -0.32% | $3.33 | 95% | $246.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 7 | 4 格林布拉特 Greenblatt 神奇公式代理 | $5,050.23 | $+50.23 | +1.00% | -0.32% | $5.99 | 95% | $248.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 8 | 6 邓普顿 Templeton 极度悲观买入 | $5,049.07 | $+49.07 | +0.98% | -0.18% | $9.36 | 85% | $756.33 | KO +22%, AAPL +13%, JNJ +23%, HD +27% | 4 |
| 9 | 15 期权卖Put价差 Short Put Spread $2,000 | $2,009.23 | $+9.23 | +0.46% | -0.04% | $0.89 | 0% | $2,017.64 | S0.40xput693, L0.40xput657 | 0 |
| 10 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,006.12 | $+6.12 | +0.31% | -0.25% | $1.88 | 0% | $2,040.26 | S0.40xput693, L0.40xput657, S0.40xcall766, L0.40xcall803 | 0 |
| 11 | 3 格雷厄姆 Graham 安全边际 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 12 | 7 卡拉曼 Klarman 现金为王 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 13 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $2,000.00 | cash | 0 |
| 14 | 11 做空动量多空 价值股 Short Momentum L/S | $4,999.42 | $-0.58 | -0.01% | -0.26% | $5.25 | 90% | $4,995.71 | BRK-B +15%, MSFT -15%, JNJ -15%, V +15%, MA +15%, HD -15% | 0 |
| 15 | 12 做空趋势多空 价值股 Short Trend L/S | $4,998.47 | $-1.53 | -0.03% | -0.26% | $3.78 | 90% | $4,096.67 | BRK-B +9%, SPY -9%, KO +9%, AAPL -9%, MSFT -9%, JNJ -9%, PG +9%, V +9%, MA +9%, HD +9% | 0 |
| 16 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $1,996.89 | $-3.11 | -0.16% | -0.56% | $0.99 | 0% | $2,022.62 | S0.40xcall766, L0.40xcall803 | 0 |
| 17 | 13 期权买Call趋势 Options Long Call $2,000 | $1,983.20 | $-16.80 | -0.84% | -0.88% | $2.26 | 0% | $1,897.90 | L0.40xcall739 | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,978.51 | $-21.49 | -1.07% | -1.22% | $4.23 | 0% | $1,810.15 | L0.40xcall730, L0.40xput730 | 0 |

Prices: BRK-B 589.4350, SPY 738.2950, KO 94.2400, AAPL 344.1500, MSFT 461.2100, JNJ 258.5600, PG 174.6000, V 447.2700, MA 683.5200, HD 331.6600

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
