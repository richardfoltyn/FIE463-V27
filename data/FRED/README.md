
# FRED data

Data from [FRED](https://fred.stlouisfed.org/), a standard data source for macroeconomic time series.

## Source time series

Frequency: `Q` = Quarterly, `M` = Monthly

| Series | Description | Units | Frequency | Source |
|------|-------------|-------|-----------|--------|
| `CPI` | Consumer Price Index for All Urban Consumers: All Items in U.S. City Average | Index (1982-84 = 100) | `M` | [Source](https://fred.stlouisfed.org/series/CPIAUCSL) |
| `FEDFUNDS` | Effective Federal Funds Rate | Percent | `M` | [Source](https://fred.stlouisfed.org/series/FEDFUNDS) |
| `GDP` | Real Gross Domestic Product | Billions of chained 2017 US dollars | `Q` | [Source](https://fred.stlouisfed.org/series/GDPC1) |
| `LFPART` | Labor Force Participation Rate | Percent | `M` | [Source](https://fred.stlouisfed.org/series/CIVPART) |
| `REALRATE` | 1-Year Real Interest Rate | Percent | `M` | [Source](https://fred.stlouisfed.org/series/REAINTRATREARAT1YE) |
| `UNRATE` | Unemployment Rate | Percent | `M` | [Source](https://fred.stlouisfed.org/series/UNRATE) |

## Annual data

- `FRED_annual.csv`: Contains *annualized* data for selected time series listed above.

    *Variables:*

    1.  `Year`
    2.  `GDP`
    3.  `CPI`
    4.  `UNRATE`
    5.  `FEDFUNDS`
    6.  `INFLATION`: Computed as percentage change of CPI

- [`FRED_annual.xlsx`](FRED_annual.xlsx) contains the annual data in Excel format.
  The workbook retains more decimal places for inflation than the CSV file.

## Monthly data

[`FRED_monthly.csv`](FRED_monthly.csv) contains one observation per month from
January 1948 through December 2025. The columns `DATE`, `Year`, and `Month`
identify the month. The remaining columns are `CPI`, `UNRATE`, `FEDFUNDS`,
`REALRATE`, and `LFPART`.
