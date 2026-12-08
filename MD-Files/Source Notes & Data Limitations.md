# Source Notes & Data Limitations

## 1. Data Sources:
The data-sets were taken from multiple sites including:
- State Bank of Pakistan (SBP) (https://easydata.sbp.org.pk/apex/f?p=10:100:16435135144644::NO)
- Federal Reserve Bank of Saint Louis (FRED) (https://fred.stlouisfed.org/series/DCOILBRENTEU)
- Food and Agriculture Organization of the United Nations (FAO) (https://www.fao.org/worldfoodsituation/foodpricesindex/en/)

## 2. Original Data-Sets:
The original data-sets comprised of 7 files, which included the files for BRENT, M2, KIBOR, USD_PKR_Conversion, Food Price Index, Private Sector Debt, and of CPI.

## 3. Variables Used:
8 variables were used in the final cleaned dataset; listed below:
- Date
- Brent
- KIBOR
- M2
- pvt
- cvr
- CPI
- food_index

## 4. Data Limitations:
- Unnecessary columns were included in each data-set, which we had to remove to ensure only the required columns are included in the data-set.
- The date format was different in the files which created problems while comparing the data. It was then resolved by changing the date format of each data-set to a single format.
- The names of the required columns were different and not descriptive to the entries, which were then changed accordignly.
- The data types were also checked and changed when required i.e: the date.