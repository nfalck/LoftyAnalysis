# LoftyAnalysis

## Repository Structure
 
### Data Collection
 
**`scrape_lofty.py`** - scrapes property characteristics from the Lofty.ai website (location, property type, token price, expected return, etc.).
 
**`track_blockchain_v7.py`** - scrapes all ASA token transfer transactions for each property from Allo.info using Selenium. Classifies transactions by semantic type (transfer, opt-in, opt-out) and flags management wallet activity.

### Data Processing
`distribution_holders.py`/ `distribution_tokensheld.py` - Computes the distribution of token holders and tokens held per property over time.

`dataset_for_panel.py`- Aggregates blockchain transactions to a property-day level and merges macro variables (VIX, 10-year Treasury, ADS index, ETH returns).

`dataset_for_panel_edit.py` - Cleans the raw panel. This is done by dropping the first trading day (STO issuance noise), removing rows with zero activity or missing macro data, and computing log transforms and z-scores.

`add_new_variables_panel.py` - Adds additional variables to the panel (VNQ returns, mortgage rates, ETH cumulative returns, ETH shock indicator).

`outflows_inflows.py` - Computes daily inflow and outflow amounts per property from wallet-level transaction data.

### Data Files
 
#### Macro Data (from FRED & external sources)
- `ADS_Index_Most_Current_Vintage.xlsx` - Aruoba-Diebold-Scotti business conditions index
- `DGS1MO_daily.xlsx` - 1-month US Treasury yield (daily)
- `DGS10_daily.xlsx` - 10-year US Treasury yield (daily)
- `eth-usd-max.csv` - ETH/USD historical prices (CoinGecko)
- `Res_mortgage_ret.xlsx` - residential mortgage returns
- `VIXCLS_daily.xlsx` - CBOE Volatility Index (daily)
- `VNQ.xlsx` - Vanguard Real Estate ETF returns

#### Scraped Data (from Lofty.ai and Allo.info)
- `properties_v7_with_ratios.xlsx` - Scraped property characteristics from Lofty.ai with computed ratios
- `holders_v7.xlsx` - Daily snapshot of token holders per property
- `overview_v7.csv` - Property-level summary statistics from allo.info
- `transactions_v7_good.csv.zip` - All on-chain token transfers (Jun 2021–Mar 2026)
- `transaction_panel_v6_clean.xlsx` - Final cleaned property-day panel
- `holders_per_property_all_v7.csv` / `holders_per_property_investors_only_v7.csv` - Holder counts including/excluding platform wallets
- `per_property_tokens_all_rounded_v7.csv` /`per_property_tokens_investors_rounded_v7.csv` - Calculated token distribution per wallet per property (one ver. with all wallets, one ver. with only investors)

#### Plotting Files

- `plotting_avg_and_median_tokens.py` - Histogram and boxplots of average and median tokens held per holder per property type (one version including all wallets and one version excluding platform wallets)
- `plotting_holders.py` - Histograms and boxplots of number of holders per property type (one version including all wallets and one version excluding platform wallets)
- `plotting_underlying.py` - Histograms and boxplots showing distribution of underlying asset price by property type 
- `plotting_ratios.py` - Histograms, boxplots and ECDFs of the token ratio by property type 

### Results
- `Regressions_v2.ipynb` - Cross-sectional OLS on property fundamentals
- `PANELOLS_V4_Net_Flows_cumulative.ipynb` - Panel OLS on cumulative net flows
- `PANELOLS_V4_Outflows_cumulative_ipynb` - Panel OLS on cumulative outflows