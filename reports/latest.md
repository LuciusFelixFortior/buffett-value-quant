# Buffett Value Quant 价值投资十派模拟盘

- Updated (UTC): 2027-01-01T15:50:04+00:00 | Runs: 43 | Inception: 2026-12-21T18:36:31.721284+00:00
- 18 strategies paper (long/short $5,000, options $2,000). Leader by return: **14 期权买Put做空方向 Options Long Put $2,000 $2,019.79**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 14 期权买Put做空方向 Options Long Put $2,000 | $2,019.79 | $+19.79 | +0.99% | -0.49% | $1.92 | 0% | $1,914.92 | L0.40xput732 | 0 |
| 2 | 17 期权铁鹰卖方 Iron Condor $2,000 | $2,013.45 | $+13.45 | +0.67% | -0.25% | $1.88 | 0% | $2,040.26 | S0.40xput693, L0.40xput657, S0.40xcall766, L0.40xcall803 | 0 |
| 3 | 16 期权卖Call价差做空 Short Call Spread $2,000 | $2,011.79 | $+11.79 | +0.59% | -0.56% | $0.99 | 0% | $2,022.62 | S0.40xcall766, L0.40xcall803 | 0 |
| 4 | 2 芒格 Munger 好公司合理价 | $5,027.80 | $+27.80 | +0.56% | -1.92% | $3.15 | 90% | $496.85 | BRK-B +22%, PG +22%, V +22%, MA +22% | 0 |
| 5 | 9 约翰·内夫 Neff 低估值成长代理 | $5,013.92 | $+13.92 | +0.28% | -1.77% | $3.15 | 90% | $496.85 | BRK-B +15%, KO +15%, AAPL +15%, PG +15%, V +15%, MA +15% | 0 |
| 6 | 5 皮奥特罗斯基 Piotroski 质量筛选代理 | $5,002.78 | $+2.78 | +0.06% | -2.08% | $10.76 | 90% | $474.17 | BRK-B +18%, KO +18%, PG +18%, V +18%, MA +18% | 0 |
| 7 | 10 德雷曼 Dreman 逆向投资 | $5,001.00 | $+1.00 | +0.02% | -1.66% | $18.05 | 85% | $703.70 | KO +17%, AAPL +20%, JNJ +21%, HD +28% | 0 |
| 8 | 3 格雷厄姆 Graham 安全边际 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 9 | 7 卡拉曼 Klarman 现金为王 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 10 | 15 期权卖Put价差 Short Put Spread $2,000 | $1,996.77 | $-3.23 | -0.16% | -0.64% | $2.73 | 0% | $2,013.69 | S0.39xput687, L0.39xput651 | 0 |
| 11 | 11 做空动量多空 价值股 Short Momentum L/S | $4,988.20 | $-11.80 | -0.24% | -0.31% | $6.29 | 90% | $4,985.22 | BRK-B +15%, MSFT -15%, JNJ -15%, PG +15%, V +15%, HD -15% | 0 |
| 12 | 8 施洛斯 Schloss 分散便宜货 | $4,987.64 | $-12.36 | -0.25% | -2.07% | $13.34 | 95% | $250.69 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 13 | 12 做空趋势多空 价值股 Short Trend L/S | $4,972.64 | $-27.36 | -0.55% | -0.56% | $4.10 | 81% | $4,548.00 | BRK-B +9%, SPY -9%, AAPL -9%, MSFT -9%, JNJ -9%, PG +9%, V +9%, MA +9%, HD +9% | 0 |
| 14 | 4 格林布拉特 Greenblatt 神奇公式代理 | $4,968.86 | $-31.14 | -0.62% | -2.26% | $7.33 | 95% | $249.86 | SPY +19%, AAPL +19%, MSFT +19%, JNJ +19%, HD +19% | 0 |
| 15 | 6 邓普顿 Templeton 极度悲观买入 | $4,953.70 | $-46.30 | -0.93% | -2.19% | $13.64 | 62% | $1,955.63 | KO +27%, HD +35% | 0 |
| 16 | 1 巴菲特 Buffett 质量折价 | $4,951.20 | $-48.80 | -0.98% | -2.42% | $8.13 | 140% | $4,829.94 | SPY +35%, MSFT -35%, JNJ -35%, HD +35% | 0 |
| 17 | 13 期权买Call趋势 Options Long Call $2,000 | $1,970.30 | $-29.70 | -1.49% | -1.52% | $8.38 | 0% | $1,970.30 | cash | 0 |
| 18 | 18 期权买跨式 Long Straddle $2,000 | $1,963.14 | $-36.86 | -1.84% | -1.99% | $4.23 | 0% | $1,810.15 | L0.40xcall730, L0.40xput730 | 0 |

Prices: BRK-B 587.0100, SPY 723.4100, KO 93.2400, AAPL 337.3300, MSFT 457.3100, JNJ 257.0900, PG 172.6300, V 434.2400, MA 663.6000, HD 319.8600

MaxDD = max drawdown from peak (incl. start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no API key. Shorts capped, 1%/yr borrow proxy; options are synthetic Black-Scholes (realized vol, fractional contracts, defined-risk short spreads only, no naked short options). Live shorting gate remains IBKR margin equity >= $2,000 + explicit authorization. Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
