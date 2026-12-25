# S&P 500 Dataset Variable Definitions

Market data as of December 24, 2026.

## Overview

- [`sp500.csv`](sp500.csv) contains 46 columns and one row per share class (503 rows).
- [`sp500-minimal.csv`](sp500-minimal.csv) contains nine of those columns and one row
  per company (500 rows). For companies with two share classes, it keeps the
  alphabetically first ticker.
- **Monetary Unit Convention**: All corporate aggregate dollar metrics (`market_cap`, `revenue`, `gross_profit`, `operating_profit`, `ebitda`, `net_income`, `total_cash`, `total_debt`, `operating_cash_flow`, `free_cash_flow`) are reported in **Million USD ($M)** without decimal digits.
- **Primary Data Sources**: Wikipedia (constituent metadata, corporate history, GICS classification) and Yahoo Finance (market valuation, fundamentals, ownership, analyst consensus).

---

## Variable Definitions

### 1. Identifiers & Corporate Metadata

| Variable | Type | Description | Source |
|:---|:---|:---|:---|
| `symbol` | String | S&P 500 stock ticker symbol (e.g., `AAPL`, `BRK.B`, `MSFT`). | Wikipedia |
| `name` | String | Legal corporate name (e.g., `Apple Inc.`, `Microsoft Corporation`). | Yahoo Finance / Wikipedia |
| `sector` | String | Global Industry Classification Standard (GICS) sector (e.g., `Information Technology`, `Financials`). | Wikipedia |
| `headquarters` | String | Location of corporate headquarters (City, State / Country). | Wikipedia |
| `date_added` | String | Date the company or constituent share class was added to the S&P 500 index (`YYYY-MM-DD`). | Wikipedia |
| `cik` | String | SEC Central Index Key, formatted as a 10-digit zero-padded string. | Wikipedia |

### 2. Corporate History & Founding

| Variable | Type | Description | Source |
|:---|:---|:---|:---|
| `founded_raw` | String | Raw founding and historical restructuring text from Wikipedia, preserving notes on major mergers, acquisitions, and spinoffs (e.g., `2000 (1799 / 1871)` for JPMorgan Chase). | Wikipedia |
| `founded_year` | Integer | Parsed primary four-digit calendar year of corporate establishment or major consolidation. | Derived from Wikipedia |

### 3. Employment & Scale

| Variable | Type | Description | Source |
|:---|:---|:---|:---|
| `employees` | Integer | Total number of reported full-time employees. | Yahoo Finance (`fullTimeEmployees`) |
| `market_cap` | Integer | Total equity market capitalization in Million USD ($M). | Yahoo Finance (`marketCap`) |

### 4. Financial Performance & Income Statement

| Variable | Type | Description | Unit / Source |
|:---|:---|:---|:---|
| `revenue` | Integer | Total revenue over trailing 12 months. | Million USD ($M) |
| `gross_profit` | Integer | Gross profit over trailing 12 months. | Million USD ($M) |
| `operating_profit` | Integer | Operating profit / operating income over trailing 12 months. | Million USD ($M) |
| `ebitda` | Integer | Earnings Before Interest, Taxes, Depreciation, and Amortization. | Million USD ($M) |
| `net_income` | Integer | Net income available to common stockholders over trailing 12 months. | Million USD ($M) |
| `gross_margin` | Float | Gross profit margin ($\text{Gross Profit} / \text{Revenue}$). | Decimal rate |
| `operating_margin` | Float | Operating profit margin ($\text{Operating Profit} / \text{Revenue}$). | Decimal rate |
| `profit_margin` | Float | Net profit margin ($\text{Net Income} / \text{Revenue}$). | Decimal rate |

### 5. Growth Dynamics & Profitability Ratios

| Variable | Type | Description | Unit / Source |
|:---|:---|:---|:---|
| `revenue_growth` | Float | Year-over-year quarterly revenue growth rate. | Decimal rate |
| `earnings_growth` | Float | Year-over-year quarterly earnings growth rate. | Decimal rate |
| `roe` | Float | Return on Equity: Net Income / Shareholder Equity. | Decimal rate |
| `roa` | Float | Return on Assets: Net Income / Total Assets. | Decimal rate |

### 6. Liquidity, Debt & Cash Flows

| Variable | Type | Description | Unit / Source |
|:---|:---|:---|:---|
| `total_cash` | Integer | Total cash, cash equivalents, and short-term investments. | Million USD ($M) |
| `total_debt` | Integer | Total balance sheet debt (short-term and long-term debt). | Million USD ($M) |
| `debt_to_equity` | Float | Total Debt to Total Equity ratio. | Ratio / Percentage |
| `operating_cash_flow` | Integer | Cash generated from operating activities over trailing 12 months. | Million USD ($M) |
| `free_cash_flow` | Integer | Free cash flow (Operating Cash Flow minus Capital Expenditures). | Million USD ($M) |

### 7. Valuation Multiples & Per-Share Fundamentals

| Variable | Type | Description | Unit / Source |
|:---|:---|:---|:---|
| `trailing_pe` | Float | Trailing Price-to-Earnings ratio (Current Price / Diluted EPS TTM). | Ratio |
| `forward_pe` | Float | Forward Price-to-Earnings ratio based on consensus forward earnings. | Ratio |
| `price_to_book` | Float | Price-to-Book ratio (Market Price / Book Value per share). | Ratio |
| `price_to_sales` | Float | Price-to-Sales ratio over trailing 12 months. | Ratio |
| `trailing_eps` | Float | Diluted Earnings Per Share over trailing 12 months in USD. | USD / share |
| `forward_eps` | Float | Consensus forward Earnings Per Share forecast in USD. | USD / share |

### 8. Dividends & Shareholder Returns

| Variable | Type | Description | Unit / Source |
|:---|:---|:---|:---|
| `dividend_yield` | Float | Indicated annualized dividend yield as a decimal rate. | Decimal rate |
| `trailing_annual_dividend_yield` | Float | Trailing 12-month dividend yield as a decimal rate. | Decimal rate |
| `trailing_annual_dividend_rate` | Float | Total dividend paid per share over the past 12 months in USD. | USD / share |
| `payout_ratio` | Float | Dividend payout ratio ($\text{Dividends Paid} / \text{Net Income}$). | Decimal rate |

### 9. Risk, Short Interest & Ownership

| Variable | Type | Description | Unit / Source |
|:---|:---|:---|:---|
| `beta` | Float | 5-year monthly beta relative to the benchmark market index. | Ratio |
| `52w_price_change` | Float | 52-week price return as a decimal rate. | Decimal rate |
| `short_interest` | Float | Short interest as a fraction of the public float. | Decimal rate |
| `held_insiders` | Float | Fraction of total shares held by corporate officers and directors. | Decimal rate |
| `held_institutions` | Float | Fraction of total shares held by institutional investors. | Decimal rate |

### 10. Analyst Consensus & Sentiment

| Variable | Type | Description | Unit / Source |
|:---|:---|:---|:---|
| `target_mean_price` | Float | Consensus 12-month mean target price in USD. | USD |
| `recommendation_mean` | Float | Mean analyst recommendation score ($1.0 = \text{Strong Buy}$, $5.0 = \text{Strong Sell}$). | Score (1.0–5.0) |
| `analyst_count` | Integer | Total number of sell-side equity research analysts covering the firm. | Count |

### 11. Financial Vintage Metadata

| Variable | Type | Description | Source |
|:---|:---|:---|:---|
| `most_recent_quarter` | String | Date (`YYYY-MM-DD`) corresponding to the company's most recent quarterly earnings report. | Yahoo Finance (`mostRecentQuarter`) |

---

## Notes on Missing Values

1. **Financial Sector Institutions**: Banks, insurance companies, and investment firms generally do not report `gross_profit`, `ebitda`, `free_cash_flow`, or standard `debt_to_equity` ratios due to specialized industry accounting practices.
2. **Non-Dividend Payers**: Companies that do not pay dividends have empty values for `dividend_yield`, `trailing_annual_dividend_yield`, and `payout_ratio`.
3. **Negative Earnings / Margins**: Valuation multiples such as `trailing_pe` are empty for unprofitable companies.
