# NSE-Kenya-2025-Power-Bi-Analysis
Power BI analysis of 2025 Nairobi Securities Exchange daily prices: returns, risk, liquidity, money flow and drawdowns, with documented Power Query cleaning and DAX measures.
# Nairobi Securities Exchange 2025: Returns, Risk and Liquidity

A Power BI report built on a full year of daily share prices from the Nairobi Securities Exchange (NSE). It answers eight questions an investor would ask, from real market data that I cleaned and modelled myself.



## What this project covers

The report has three pages. Each page answers one group of questions.

| Question | Page | What you see |
|---|---|---|
| Which stocks gave the best and worst return? | Returns | Top 10 and bottom 10 charts, a detail table |
| Which sectors performed best? | Returns | Median and average return by sector |
| How did returns change from January to December? | Returns | Cumulative return line, monthly return table |
| Which stocks are the riskiest? | Risk and Liquidity | Volatility ranking, risk against reward chart |
| Which stocks can be bought and sold easily? | Risk and Liquidity | Trading frequency table, traded value chart |
| Which stocks are near their yearly high or low? | Risk and Liquidity | Position within the 12-month range |
| Where is the money flowing? | Market Activity | Traded value by month and sector, share by sector |
| Which stocks fell the most from a peak? | Market Activity | Biggest fall from a peak, fall over time |

## Main findings

| Finding | Figure |
|---|---|
| NSE All-Share Index, 2 Jan to 31 Dec 2025 | About +49% |
| Stocks that rose, fell, or finished flat (65 stocks) | 49, 9 and 7 |
| Median stock return | About +38% |
| Best return: Uchumi Supermarket | +544%, but the price only moved from KES 0.16 to KES 1.03 |
| Worst return: Umeme | About -53% |
| Banking and Telecommunication share of traded value | About 80% of roughly KES 145 billion |
| Busiest month | September, about KES 22.7 billion, nearly three times March |
| Stocks that never traded in 2025 | 6 |
| Regularly traded stocks that closed within 8% of their 12-month high | None |

Two points help in reading these numbers. A percentage gain on a very cheap share looks large even when the price change is small, so the report shows prices next to returns. A stock that never traded shows a flat price because nothing happened, not because it was stable, so rankings that need fairness count only stocks that traded on at least 100 days.

## The data

 Source  *Kenya Nairobi Securities Exchange (NSE) All Stocks Prices 2025*, compiled by Barack Wanjawa, Mendeley Data |


## What I did in Power Query

The raw prices file could not be used as it arrived. Before cleaning each column, I checked what its odd values actually meant, because the same symbol meant different things in different places. Every number below was checked against the file.

### Prices file

| Column | What was wrong | What I did and why |
|---|---|---|
| Name | Two companies changed their name during 2025, so one stock code carried two different names | Removed it. Company names now come from the sector file, which has one name per stock |
| Previous | One cell held "-" instead of a price. It was the first trading day of an ETF, so there was no earlier price | Left it blank. Filling it would have invented a number |
| Change | The file used "-" 5,256 times. In every one of those rows the closing price equalled the previous price | Replaced with 0, because the dash meant "no change", not "missing" |
| Change% | One cell held "#VALUE!" (an Excel error copied into the CSV), dashes meant no change, and every value ended in "%" | Blanked the error, replaced dashes with 0, removed the "%" sign and converted the column to a number |
| Volume | A dash meant two different things. For the 8 index series, volume does not apply. For stocks, it meant no shares traded | Created Volume_Clean: left blank for indices and set to 0 for stocks with no trades. Added Has_Volume (true or false) and removed the original column |
| Adjusted Price | Every value was "-" | Removed the column |
| Day Price, Day High, Day Low, 12m High, 12m Low | Clean numbers | Kept, and renamed to names without spaces (Close, Day_High, Day_Low, High_12m, Low_12m) |
| 33 rows | The closing price fell outside that day's low to high range | Flagged them in Price_Outside_Day_Range instead of deleting them |

One step went wrong and I caught it. My first version of the replacement for the dashes also deleted the minus sign inside every negative number, so -0.77% became 00.77%, and every price fall looked like a gain. I found it by comparing Change against the sign in Change%, then fixed it by making the replacement match only a cell that is exactly "-". I now check the sign of negative values after any replace step.

I also added three calculated columns.

| New column | What it holds | Why |
|---|---|---|
| Daily_Return | Close divided by Previous, minus 1 | Needed to measure volatility |
| Traded_Value | Close multiplied by Volume_Clean | Needed to show where the money flows |
| Large_Move_Flag | True when the daily return is above 30% in either direction | Marks five jumps that may be corporate actions the data does not explain |



### Checks after cleaning

| Check | Result |
|---|---|
| Rows in the prices table | 18,106, the same as the raw file |
| Distinct stock codes | 75 |
| Errors in any column | 0 |
| Negative values in Change | 5,932 (the same as in the raw file) |
| Rows flagged outside the day's range | 33 |

## Data model

The model is a **star schema**. In a star schema, one central table holds the measurements (the "fact" table), and smaller tables around it describe those measurements (the "dimension" tables). Here, the central table is the daily prices, and two small tables describe each stock and each date.

| Table | Role | Key column |
|---|---|---|
| NSE_Prices | Fact table, one row per security per trading day | Code, Date |
| NSE_Sectors | Dimension table, one row per security: name, sector, instrument type | Code |
| DateTable | Dimension table, one row per calendar day of 2025: year, quarter, month | Date |

| Relationship | Type | Direction |
|---|---|---|
| NSE_Prices[Code] to NSE_Sectors[Code] | Many to one: many daily rows belong to one stock | Single, from NSE_Sectors to NSE_Prices |
| NSE_Prices[Date] to DateTable[Date] | Many to one: many stock rows share one calendar day | Single, from DateTable to NSE_Prices |

"Many to one" means that each row on the many side (a daily price) points to exactly one row on the one side (a stock, or a date). Filtering a sector or a month therefore filters the prices automatically. Both relationships are active, and there are no joins on names.

## DAX measures

| Group | Measures |
|---|---|
| Returns | First Close, Last Close, Return %, Return Rank, Sector Avg Return, Sector Median Return |
| Risk | Daily Volatility, Annualised Volatility, Annualised Volatility Ex Large Moves |
| Liquidity | Trading Days, Days Traded, Pct Days Traded, Avg Volume On Traded Days, Avg Daily Traded Value, Liquidity Class |
| Money flow | Total Traded Value, Traded Value Share |
| Position in the year's range | Latest 12m High, Latest 12m Low, Position In 12m Range, Distance From 12m High and Low |
| Through the year | Cumulative Return %, Monthly Return % |
| Falls from a peak | Running Peak, Drawdown %, Max Drawdown %, Drop From Year Peak % |
| Summary cards | Stocks Up, Stocks Down, Stocks Flat, Best Return, Worst Return, Liquid Stock Count |

## Limitations

Returns are price returns and exclude dividends, because the adjusted price column in the source is empty, so high-dividend stocks are understated. Five daily moves above 30% may be corporate actions or relistings. The data does not say, so I flagged them and show a volatility measure that excludes them. The findings describe 2025 only.



## About

Built by Jemimimah Mwangangi, a finance analyst based in Nairobi, working towards data and financial analysis roles. I am open to conversations about work: [LinkedIn link].

## Credit

Price data: Barack Wanjawa, *Kenya Nairobi Securities Exchange (NSE) All Stocks Prices 2025*, Mendeley Data, CC BY 4.0.
