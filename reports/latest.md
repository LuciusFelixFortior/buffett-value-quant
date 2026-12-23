# Buffett Value Quant 价值投资十派模拟盘

- Updated (UTC): 2026-12-23T01:41:28+00:00 | Runs: 6 | Inception: 2026-12-21T18:36:31.721284+00:00
- 10 strategies x $5,000 paper. Leader: **2 芒格 Munger 好公司合理价 $5,053.14**

| # | Strategy | Equity | P&L | Return | MaxDD | Fees paid | Gross | Cash | Positions | Trades this run |
|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 2 芒格 Munger 好公司合理价 | $5,053.14 | $+53.14 | +1.06% | -0.06% | $3.15 | 90% | $496.85 | BRK-B +22%, PG +22%, V +22%, MA +22% | 0 |
| 2 | 5 皮奥特罗斯基 Piotroski 质量筛选代理 | $5,043.08 | $+43.08 | +0.86% | -0.06% | $8.21 | 90% | $490.06 | BRK-B +18%, KO +18%, PG +18%, V +18%, MA +18% | 2 |
| 3 | 9 约翰·内夫 Neff 低估值成长代理 | $5,040.39 | $+40.39 | +0.81% | -0.06% | $3.15 | 90% | $496.85 | BRK-B +15%, KO +15%, AAPL +15%, PG +15%, V +15%, MA +15% | 0 |
| 4 | 6 邓普顿 Templeton 极度悲观买入 | $5,016.80 | $+16.80 | +0.34% | -0.06% | $5.06 | 76% | $1,143.91 | AAPL +12%, JNJ +28%, HD +35% | 1 |
| 5 | 1 巴菲特 Buffett 质量折价 | $5,007.61 | $+7.61 | +0.15% | -0.07% | $3.33 | 95% | $246.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 6 | 4 格林布拉特 Greenblatt 神奇公式代理 | $5,004.96 | $+4.96 | +0.10% | -0.10% | $5.99 | 95% | $248.67 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 0 |
| 7 | 10 德雷曼 Dreman 逆向投资 | $5,003.94 | $+3.94 | +0.08% | -0.07% | $8.35 | 85% | $702.97 | KO +23%, MSFT +28%, JNJ +34% | 2 |
| 8 | 8 施洛斯 Schloss 分散便宜货 | $5,001.03 | $+1.03 | +0.02% | -0.11% | $9.99 | 95% | $248.47 | SPY +24%, MSFT +24%, JNJ +24%, HD +24% | 4 |
| 9 | 3 格雷厄姆 Graham 安全边际 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |
| 10 | 7 卡拉曼 Klarman 现金为王 | $5,000.00 | $+0.00 | +0.00% | 0.00% | $0.00 | 0% | $5,000.00 | cash | 0 |

Prices: BRK-B 584.1700, SPY 728.7000, KO 93.2800, AAPL 341.5400, MSFT 458.9100, JNJ 254.4200, PG 173.9400, V 438.7200, MA 669.8800, HD 330.4400

MaxDD = max drawdown from peak (incl. $5,000 start); Fees paid = cumulative simulated costs; Gross = target gross exposure. Risk detail: python3 analytics.py. Pure paper simulation. No real orders, no leverage (FX 1x gross cap). Costs deducted. Price-based proxies of public ideas, not the named investors' formulas, no endorsement. Not investment advice.
