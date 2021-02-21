This document is an in-depth description of the guldgruvan MySQL database.

# Database structure
This section explains the overall design of the database, including triggers and dependencies between the different tables.
Assuming no major changes are done to the database structure, this section should stay relatively constant.

The database is divided into sections, or parts. Each part contains its own type of data and has an independent data source. Although the parts have different types of information and different data sources they are dependent on one another.

guldgruvan is currently composed by three different parts
1. The **Börsdata** part,
2. The **Currency** part,
3. The **Portfolio** part.

## Börsdata Database Part
This part of the database is designed to store all available data from [Börsdata](https://borsdata.se/), and some non-Nordic instruments.
The reason for non-Nordic instruments being present is that the entries in the Holdings and Transactions tables have a foreign key constraint on the instruments table, i.e. by letting non-Nordic instruments reside in the instruments table we can make transactions with non-Nordic instruments. Do however note that any information about these non-Nordic instruments is not stored in guldgruvan.

### Tables and triggers
The following table presents all the tables in the börsdata part of the database together with their respective triggers.
|Table Name| Trigger | Description | 
|----------|---------|-------------|
| instruments | NONE | Stores Nordic instruments and their metadata. Stores name and yahoo symbol of non-Nordic instruments we have made transactions with.
| Splits | Split adjusts every entry before split date in Prices. | Stores splits carried out on Nordic instruments. |
| Prices | NONE | Stores daily prices and volume for Nordic instruments. |
| ReportsYear | NONE | Stores yearly reports for Nordic instruments. |
| ReportsQuarter | NONE | Stores quarterly reports for Nordic instruments. |
| UpdateLog | NONE | Stores information about updates of börsdata part preformed by the updating system. |

## Currency Database Part
This part of the database is designed to store curerncies and exchange rates from the European Central Bank's [API](https://exchangeratesapi.io/).

### Tables and triggers
The following table presents all the tables in the currency part of the database together with their respective triggers.
|Table Name| Trigger | Description | 
|----------|---------|-------------|
| currencies | NONE | Stores all currencies available through ECB's [API](https://exchangeratesapi.io/) Q4 2020. |
| ExchangeRates | NONE | Stores daily exchange rates for every currency in currencies table. |
| ExchangeUpdateLog | NONE | Stores information about updates of currency part preformed by the updating system. |


## Portfolio Database Part
This part of the database is designed to handle and store transactions made by CCM for portfolios using real money as well as portfolios using fictive money. Note that this part of guldgruvan does not, in any way, replace a broker when it comes to real-money-portfolios. Instead this part is used to track our performance and to be able to easily display our different portfolios' returns on, e.g., a website.

All price data in this part of the database is in SEK. Each transaction is done within a portfolio, which needs to be manually created before the transaction is inserted into the Portfolios table. 

### Tables and triggers
|Table Name| Trigger | Description | 
|----------|---------|-------------|
| Holdings | NONE | Stores holdings. An active holdings has no end price or end date whilst a non-active has both. This table is not to be manipulated directly (given that is is not holding of cash instrument). Instead it is manipulated by the triggers defined in the Transactions table. |
| Portfolios | Upon insert a new row will be inserted into Holdings representing the free cash in the portfolio. The identification of the cash holding for each portfolio is done through the relation: `holdingId = -portfolioId`. The amount of cash in the portfolio needs to be set by editing the quantity of this holding, note that the resolution is 0.001 SEK. | Stores portfolios both dev (fictive money) and non-dev (real money). |
| Transactions | If shares of an instrument are bought a new entry in the Holdings table will be created. If we are currently holding the instrument that is bought the `startPrice` will be recalculated as the weighted average. If shares are sold `quantity` is decreased by that amount and the value of the transaction added to the cash holding for corresponding portfolio. If all stocks are sold the same course of actions is triggered but the `endDate` is update to `transactionDate` of the transaction. If a new transaction is added buying shares of an already owned, but sold, instrument, a new row in `Holdings` will be inserted. | Stores all transactions. |
| PortfoliosUpdateLog | NONE | Stores information about updates of currency part preformed by the updating system. |

# Available Data in Database
## Holdings Table
Any given holding can have two states, either open or closed. An open holding is a holding with a Null valued endDate and endPrice. A closed holding is a holding with a non Null endDate and endPrice. When a holding becomes closed it is never again altered, thus if one buys an instrument with a portfolio that has a closed holding of the same instrument, a new holding is opened.

It is furthermore important to note that for every portfolio with id `portfolioId` there exists a holding with id `holdingId = -portfolioId` wich keeps track of the money in the given portfolio. Whenever a transaction is made a trigger deletes or adds the corresponding amout to this holding. This holding is automatically created when a new portfolio is created, but the amoy of money in the portfolio, and its resolution, has to be set by hand.

|Column name| Data type | NULL | Description |
|-----------|-----------|------|-------------|
|holdingId|int(11)|No|ID to identify holding|
|instrumentId|int(11)|No|ID to identify related instrument|
|portfolioId|int(11)|No|ID to identify related portfolio|
|quantity|int(11)|No|Number of shares owned|
|startDate|date|No|Date of first acquisition of given instrument in given portfolio|
|endDate|date|Yes|Date of transaction giving quantity = 0|
|startPrice|double|No|Weighted avrage for the share price of all transaction for the given instrument in the given portfolio|
|endPrice|double|Yes|Share price in the transaction creating an endDate|

This table should only be altered when changing the quantity and or resolution of the cash within a given portfolio.

## instruments Table
Whithin the instruments table there exists two different type of instruments; those wich can be fetched using börsdatas API, and those which cannot. If the `borsdataId` entry is NULL for an instrument, it belongs to the second group. These non-börsdata instruments has a lot less information related to them, but there existance in this table is needed for the portfoilio part of the database.

There is, furthermore, one special instrument with `instrumentId = -1` which corresponds to cash. This instrument is needed for the portfolio part of the database to function corretly.

|Column name| Data type | NULL | Description |
|-----------|-----------|------|-------------|
|instrumentId|int(11)|No|ID to identify instrument|
|name|varchar(45)|No|Name of instrument|
|urlName|varchar(45)|Yes|Pathway to instrument on börsdata.se|
|instrument|int(11)|Yes|Instrument type|
|isin|varchar(45)|Yes|International Securities Identification Number|
|ticker|varchar(45)|Yes|Also known as instrument symbol|
|yahoo|varchar(45)|Yes|Yahoos extended symbol notation|
|sectorId|int(11)|Yes|ID identifying within which sector the instrument is|
|markedId|int(11)|Yes|ID identifying within which market the instrument is|
|branchId|int(11)|Yes|ID identifying within which branch the instrument is|
|countryId|int(11)|Yes|ID identifying within which country the instrument is located in|
|listingDate|date|Yes|Date of stock exchange listing of the instrument|
|borsDataId|int(11)|Yes|ID to identify instrument in börsdata.se API|
|insertDate|datetime|No|Date of insertion into guldgruvan|

## Portfolios Table
When creating a new portfolio a trigger inserts a new holding in the Holdings table representing the free cash in the portfolio. Note that the amout of cash and its resolution has to be set in the Holdings table manually.

|Column name| Data type | NULL | Description |
|-----------|-----------|------|-------------|
|portfolioId|int(11)|No|ID identifying portfolio|
|portfolioName|varchar(45)|No|Name of portfoilio|

## PortfoliosUpdateLog Table
This table keeps track of the updates made to the portfolio part of guldgruvan from outer sources. Since the only part that one, yet, ought to alter for outside the databse is the portfolios table, only those changes are logged.

|Column name| Data type | NULL | Description |
|-----------|-----------|------|-------------|
|updateId|int(11)|No|ID identifying update|
|updateDate|datetime|No|Finishing time and date for given update|
|transactionInserts|int(11)|No|Number of insertions in portfolios table|

## Prices Table
This table contains 20 years, plus the time since the first update in UpdateLog was made, of prices for every börsdata instrument with daily resolution.

|Column name| Data type | NULL | Description |
|-----------|-----------|------|-------------|
|priceId|int(11)|No|ID for identifying row|
|instrumentId|int(11)|No|Identify related instrument|
|date|date|No|Date of price|
|high|double|Yes|Highest price of day|
|low|double|Yes|Lowest price of day|
|open|double|Yes|Opening price of day|
|close|double|Yes|Closing price of day|
|volume|int(11)|Yes|Shares traded during day|
|insertDate|datetime|No|Date and time of row insert|

## ReportsQuarter Table
This table contains 40 quarters, plus the time since the first update in UpdateLog was made, of quarterly reports for every börsdata instrument.

|Column name| Data type | NULL | Description |
|-----------|-----------|------|-------------|
|ReportId|int(11)|No|ID for identifying report|
|instrumentId|int(11)|No|ID for identifying instrument|
|year|year(4)|No|Year of report|
|quarter|int(11)|Yes|Quarter of report|
|revenues|float|Yes|Revenues fot given intrument and report|
|gross_Income|float|Yes|Gross income of given intrument and report|
|operating_Income|float|Yes|Operating income of given instrument and report|
|profit_Before_Tax|float|Yes|Profit before taxes of given instrument and report|
|profit_To_Equity_Holders|float|Yes|Profit to equity holders of given instrument and report|
|earnings_Per_Share|float|Yes|Earnings per share of given instrument and report|
|number_Of_Shares|float|Yes|Numbe of shares of given instrument and report|
|dividend|float|Yes|Dividend of given instrument and report|
|intangible_Assets|float|Yes|Intangible assets of given instrument and report|
|tangible_Assets|float|Yes|Tangible assest of given instrument and report|
|financial_Assets|float|Yes|Financial assets of given instrument and report|
|non_Current_Assets|float|Yes|Non-current assets of given instrument and report|
|cash_And_Equivalents|float|Yes|Cash and equivalents of given instrument and report|
|current_Assets|float|Yes|Current assets of given instrument and report|
|total_Assets|float|Yes|Total asstes of given instrument and report|
|total_Equity|float|Yes|Total equity of given instrument and report|
|non_Current_Liabilities|float|Yes|Non-current liabliities of given instrument and report|
|current_Liabilities|float|Yes|Current liabliities of given instrument and report|
|total_Liabilities_And_Equity|float|Yes|Total liabliities and equity of given instrument and report|
|net_Debt|floayt|Yes|Net debt of given instrument and report|
|cash_Flow_From_Operating_Activities|float|Yes|Cash flow from operating activities of given instrument and report|
|cash_Flow_From_Investing_Activities|float|Yes|Cash flow from investing activities of given instrument and report|
|cash_Flow_From_Financing_Activities|float|Yes|Cash flow from financing activities of given instrument and report|
|cash_Flow_For_The_Year|float|Yes|Cash flow for the year of given instrument and report|
|free_Cash_Flow|float|Yes|Freeee cash flow of given instrument and report|
|stock_Price_Average|float|Yes|Stock price avrage for given instrument and report|
|stock_Price_High|float|Yes|Stock price high for given instrument and report|
|stock_Price_Low|float|Yes|Stock price low for given instrument and report|
|report_Start_Date|datetime|Yes|Start of report period for given report|
|report_End_Date|datetime|Yes|End of report period for given report|
|broken_Fiscal_Year|tinyint(1)|Yes|Bool indicating whether given instrument has a broken fiscal year|
|insertDate|datetime|No|Date of instert into guldgruvan|


## ReportsYear Table
This table contains 20 years, plus the time since the first update in UpdateLog was made, of yearly reports for every börsdata instrument.

|Column name| Data type | NULL | Description |
|-----------|-----------|------|-------------|
|ReportId|int(11)|No|ID for identifying report|
|instrumentId|int(11)|No|ID for identifying instrument|
|year|year(4)|No|Year of report|
|revenues|float|Yes|Revenues fot given intrument and report|
|gross_Income|float|Yes|Gross income of given intrument and report|
|operating_Income|float|Yes|Operating income of given instrument and report|
|profit_Before_Tax|float|Yes|Profit before taxes of given instrument and report|
|profit_To_Equity_Holders|float|Yes|Profit to equity holders of given instrument and report|
|earnings_Per_Share|float|Yes|Earnings per share of given instrument and report|
|number_Of_Shares|float|Yes|Numbe of shares of given instrument and report|
|dividend|float|Yes|Dividend of given instrument and report|
|intangible_Assets|float|Yes|Intangible assets of given instrument and report|
|tangible_Assets|float|Yes|Tangible assest of given instrument and report|
|financial_Assets|float|Yes|Financial assets of given instrument and report|
|non_Current_Assets|float|Yes|Non-current assets of given instrument and report|
|cash_And_Equivalents|float|Yes|Cash and equivalents of given instrument and report|
|current_Assets|float|Yes|Current assets of given instrument and report|
|total_Assets|float|Yes|Total asstes of given instrument and report|
|total_Equity|float|Yes|Total equity of given instrument and report|
|non_Current_Liabilities|float|Yes|Non-current liabliities of given instrument and report|
|current_Liabilities|float|Yes|Current liabliities of given instrument and report|
|total_Liabilities_And_Equity|float|Yes|Total liabliities and equity of given instrument and report|
|net_Debt|floayt|Yes|Net debt of given instrument and report|
|cash_Flow_From_Operating_Activities|float|Yes|Cash flow from operating activities of given instrument and report|
|cash_Flow_From_Investing_Activities|float|Yes|Cash flow from investing activities of given instrument and report|
|cash_Flow_From_Financing_Activities|float|Yes|Cash flow from financing activities of given instrument and report|
|cash_Flow_For_The_Year|float|Yes|Cash flow for the year of given instrument and report|
|free_Cash_Flow|float|Yes|Freeee cash flow of given instrument and report|
|stock_Price_Average|float|Yes|Stock price avrage for given instrument and report|
|stock_Price_High|float|Yes|Stock price high for given instrument and report|
|stock_Price_Low|float|Yes|Stock price low for given instrument and report|
|report_Start_Date|datetime|Yes|Start of report period for given report|
|report_End_Date|datetime|Yes|End of report period for given report|
|broken_Fiscal_Year|tinyint(1)|Yes|Bool indicating whether given instrument has a broken fiscal year|
|insertDate|datetime|No|Date of instert into guldgruvan|

## Splits Table
This table contains all fetchable spilts from börsdata's API. Note that there exist a trigger on this table that adjusts the historical prices for the related instrument upon split insertion.

|Column name| Data type | NULL | Description |
|-----------|-----------|------|-------------|
|splitId|int(11)|No|ID for identifying split|
|instrumentId|int(11)|No|ID for identifying instrument|
|splitType|varchar(45)|Yes|Defining the type of split|
|ratio|double|Yes|Splita ratio|
|splitDate|datetime|Yes|Date of split|
|insertDate|datetime|No|Date of instert into guldgruvan|

## Transactions Table
This table contains all transactions logged in [CCM innehav](https://docs.google.com/spreadsheets/d/13OjDI-VW3asHnmFFj-gToyumyFVKKVh2LAGSuICartY/edit?usp=sharing). Note that there exist a trigger on this table that, upon insertion, updates the Holdings table. The trigger either opens/closes a holding or it updates a holding due to a transaction selling a part of out holding, or a transaction acquiring more shares of an already owned instrument.

|Column name| Data type | NULL | Description |
|-----------|-----------|------|-------------|
|transactionId|int(11)|No|ID for identifying transaction|
|instrumentId|int(11)|No|ID for identifying instrument|
|portfolioId|int(11)|No|ID for identifying portfolio|
|transactionDate|date|No|Date of transaction|
|quantity|int(11)|No|Quantity bought or sold in transaction|
|sharePrice|double|No|Price of share in transaction|
|soldBool|tinyint(1)|No|Bool indicating whether a transaction is sell or buy|

## UpdateLog Table
This table keeps track of the updates made to the Splits, Reports, Prices and instruments tables.

|Column name| Data type | NULL | Description |
|-----------|-----------|------|-------------|
|updateId|int(11)|No|ID for identifying update|
|updateDate|datetime|No|Date when update finished|
|instrumentInserts|int(11)|No|Number of instrumenst inserted into instruments table during update|
|priceInserts|int(11)|No|Number of prices inserted into Prices table during update|
|reportsUpdated|tinyint(1)|No|Bool indicating whether script updating reports tables was run during update|
|reportsQInserts|int(11)|No|Number of quarter reports instered into reportsQuarter table during update|
|reportsYInserts|int(11)|No|Number of year reports instered into reportsYear table during update|
|splitInserts|int(11)|No|Number of splits instered into Splits table during update|