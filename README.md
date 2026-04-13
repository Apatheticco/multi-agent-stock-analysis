# Multi-Agent Stock Analysis

> 🤖 19 AI Analyst Agents + Risk Manager + Portfolio Manager — a Claude Code Skill inspired by [ai-hedge-fund](https://github.com/virattt/ai-hedge-fund)

## What is this?

A **Claude Code Skill** that simulates an AI hedge fund with 21 independent agents analyzing any US stock from multiple investment philosophies simultaneously.

```
/multi-agent-stock-analysis AAPL
```

## Architecture

```
┌─────────────────────────────────────────────────┐
│              19 Analyst Agents                  │
│                                                 │
│  Group A: 8 Legendary Investors                 │
│  ① Buffett  ② Graham  ③ Munger  ④ Burry        │
│  ⑤ Ackman   ⑥ Wood    ⑦ Lynch   ⑧ Fisher       │
│                                                 │
│  Group B: 5 Modern Masters                      │
│  ⑨ Damodaran  ⑩ Druckenmiller  ⑪ Taleb         │
│  ⑫ Pabrai     ⑬ Jhunjhunwala                   │
│                                                 │
│  Group C: 6 Quantitative Analysts               │
│  ⑭ Valuation  ⑮ Fundamentals  ⑯ Technicals     │
│  ⑰ Sentiment  ⑱ News          ⑲ Growth         │
└────────────────────┬────────────────────────────┘
                     ▼
         ⑳ Risk Manager (position sizing)
                     ▼
         ㉑ Portfolio Manager (LLM synthesis)
```

Each analyst agent independently evaluates the stock using its own investment philosophy and outputs:
- **Signal**: Bullish / Bearish / Neutral
- **Confidence**: 0–100
- **Key rationale**: 2–3 supporting arguments

The **Risk Manager** sets position limits based on volatility, VIX, and drawdown risk.  
The **Portfolio Manager** synthesizes all 19 signals via LLM judgment (no fixed weights) — just like the original ai-hedge-fund.

## Agent Philosophies

| # | Agent | Focus |
|---|-------|-------|
| ① | **Buffett** | Moat + Owner Earnings + margin of safety |
| ② | **Graham** | NCAV + Graham Number + deep value |
| ③ | **Munger** | Quality compounders + ROIC > WACC |
| ④ | **Burry** | Contrarian + short signals + distortion |
| ⑤ | **Ackman** | Catalysts + margin expansion + activism |
| ⑥ | **Wood** | Disruptive innovation + S-curve adoption |
| ⑦ | **Lynch** | PEG ratio + company classification |
| ⑧ | **Fisher** | Margin trends + R&D efficiency |
| ⑨ | **Damodaran** | Narrative + numbers consistency |
| ⑩ | **Druckenmiller** | Macro alignment + 18-month forward |
| ⑪ | **Taleb** | Fragility + convexity + tail risk |
| ⑫ | **Pabrai** | Dhandho: downside protection + upside optionality |
| ⑬ | **Jhunjhunwala** | Panic buying + industry penetration |
| ⑭ | **Valuation** | 4-model DCF + multiples |
| ⑮ | **Fundamentals** | 4-dimension health check (A–F grades) |
| ⑯ | **Technicals** | RSI / EMA / SMA trend analysis |
| ⑰ | **Sentiment** | Insider trading + Wall Street consensus |
| ⑱ | **News** | Media sentiment analysis |
| ⑲ | **Growth** | Growth momentum + Beat streak + PEG |

## Requirements

### MCP Server

This skill requires the **premium-mcp** server with access to:
- **FMP (Financial Modeling Prep)** — financial statements, ratios, DCF, technicals, insider trading
- **FRED** — macroeconomic data (Treasury yields, VIX, etc.)
- **Followin** — financial news search

### Setup

1. Clone this repo into your project:
   ```bash
   git clone https://github.com/Apatheticco/multi-agent-stock-analysis.git .claude/commands/multi-agent-stock-analysis
   ```
   Or simply copy `.claude/commands/multi-agent-stock-analysis.md` into your project's `.claude/commands/` directory.

2. Ensure your MCP server provides these tools:
   - `finance_tool_income_statement`, `finance_tool_balance_sheet_statement`, `finance_tool_cash_flow_statement`
   - `finance_tool_earnings`, `finance_tool_ratios_ttm`, `finance_tool_key_metrics_ttm`
   - `finance_tool_quote`, `finance_tool_discounted_cash_flow`, `finance_tool_enterprise_values`
   - `finance_tool_financial_growth`, `finance_tool_historical_price_eod_full`
   - `finance_tool_insider_trading_latest`
   - `finance_tool_technical_indicators_rsi`, `finance_tool_technical_indicators_ema`, `finance_tool_technical_indicators_sma`
   - `finance_tool_stable_request` (fallback for profile, analyst_estimates, stock_price_change)
   - `search_finance_news`
   - `fred_get_series`

3. Use in Claude Code:
   ```
   /multi-agent-stock-analysis NVDA
   ```

## Usage Examples

```
帮我全面分析AAPL
TSLA值不值得买
多维度看一下NVDA
/multi-agent-stock-analysis MSFT
```

## Credits

Inspired by [virattt/ai-hedge-fund](https://github.com/virattt/ai-hedge-fund) — reimplemented as a single Claude Code Skill using MCP tools instead of Python agents.

## License

MIT
