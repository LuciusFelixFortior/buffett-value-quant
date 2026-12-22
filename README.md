# Buffett Value Quant 价值投资十派模拟盘

价值投资为主：巴菲特排第1，往后9位价值派。每派独立 $5,000 模拟账户，同标的池比净值。

## 规则（预先写死，不临场改）
- **10 个策略，每策略独立起始 $5,000**（本库共 $50,000 模拟资金），纯模拟，不连券商/交易所、不下真单、不动真钱、无 API key。
- 标的（10 个）：BRK-B, SPY, KO, AAPL, MSFT, JNJ, PG, V, MA, HD
- 价格折价代理（相对长期趋势便宜程度），未接入财报基本面，不是各投资人本人公式。
- 信号用已完成日线（无未来函数），GitHub Actions **每15分钟**跑一次（`*/15 * * * *` UTC，可能延迟几分钟）；单标的上限35%（余下现金）；目标仓位变化 ≥3% 才调仓，单边成本 7 bps 已扣。
- 记账：`state.json`（10 账户状态）、`ledger.csv`（逐策略净值流水）、`trades.csv`（逐笔成交）、`reports/latest.md`（排行榜），每次跑完自动提交回仓库。
- **谁挣钱谁当主力**：满 20 个前向交易日后净值最高者为主力，挑战者须高出 2% 才换主力；亏钱的改策略并记录原因，不改历史账。历史回测只作参考，前向净值才算数。

## 10 策略
| 策略 | 类型 | 参数 |
|---|---|---|
| 1 巴菲特 Buffett 质量折价 | discount | {"window": 200, "top_n": 5, "gross": 0.95, "proportional": true, "min_score": -0.05} |
| 2 芒格 Munger 好公司合理价 | quality_trend | {"window": 200, "mom": 120, "top_n": 4, "gross": 0.9} |
| 3 格雷厄姆 Graham 安全边际 | discount | {"window": 200, "top_n": 6, "gross": 0.8, "proportional": true, "min_score": 0.05} |
| 4 格林布拉特 Greenblatt 神奇公式代理 | discount | {"window": 120, "top_n": 5, "gross": 0.95, "min_score": -0.02} |
| 5 皮奥特罗斯基 Piotroski 质量筛选代理 | quality_trend | {"window": 120, "mom": 60, "top_n": 5, "gross": 0.9} |
| 6 邓普顿 Templeton 极度悲观买入 | rsi_reversion | {"window": 14, "top_n": 4, "gross": 0.85, "proportional": true, "min_score": 0.15} |
| 7 卡拉曼 Klarman 现金为王 | discount | {"window": 250, "top_n": 3, "gross": 0.6, "proportional": true, "min_score": 0.1} |
| 8 施洛斯 Schloss 分散便宜货 | discount | {"window": 150, "top_n": 8, "gross": 0.95, "min_score": 0.0} |
| 9 约翰·内夫 Neff 低估值成长代理 | quality_trend | {"window": 150, "mom": 90, "top_n": 6, "gross": 0.9} |
| 10 德雷曼 Dreman 逆向投资 | bollinger_reversion | {"window": 50, "top_n": 4, "gross": 0.85, "proportional": true, "min_score": 0.8} |

## 本地跑
```bash
python3 -m unittest test_paper -v
python3 paper.py
```
零依赖（Python 标准库），数据源 Yahoo Finance 免费日线，无需 API key。

## 上 GitHub Actions（免费）
1. 建公开仓库 `buffett-value-quant`（勾 Add README），把本目录文件推上去。
2. 仓库 Actions 页新建 workflow，把 `.github/workflows/paper.yml` 内容贴进去提交（App 无 workflows 权限，必须本人贴一次）。
3. 点 Run workflow 立刻跑第一次；之后每15分钟自动跑、自动提交账本。公开仓 Actions 免费。

## 免责
公开理念的量化近似，非命名投资人本人公式，无背书。模拟收益不代表实盘。实盘须另行明确授权。
