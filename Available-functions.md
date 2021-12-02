#### Retrieving data:
* ```instruments()``` 
Returns a dataframe with all available instruments and their metadata <br><br>
* ```prices_daily(instrument, first, last)```
Returns a dataframe with daily price data for a ticker 
	* ```instrument``` [string, yahoo ticker]
	* ```first``` [string, format ```'YYYY-MM-DD'```] First date of prices, omitting this returns data from first available date
	* ```last``` [string, format ```'YYYY-MM-DD'```] Last date of prices, omitting this returns data until last available date<br><br>
* ```report_year(instrument, year)```
Returns a dataframe with figures from an annual report
	* ```instrument``` [string, yahoo ticker] 
	* ```year``` [string, format ```'YYYY'```]  Report year<br><br>
* ```datasets(dataset)```
Returns a table from the ```datasets``` schema in Guldgruvan
	* ```dataset``` [string, name of table to fetch from ```datasets``` schema] 
	
#### Managing portfolios
* ```portfolios()```
Returns a dataframe with portfolios and their metadata [NOT IMPLEMENTED YET]<br><br>
* ```get_portfolio(portfolio)```
Returns a dataframe with value of holdings in portfolio [NOT IMPLEMENTED YET]
	* ```portfolio``` [string] Name of portfolio<br><br>
* ```open_portfolio(name, initial_value, locale='nordic')```
Creates a new portfolio [NOT IMPLEMENTED YET]
	* ```name``` [string] Name of new portfolio
	* ```initial_value``` [int] Initial cash holding in portfolio in SEK 
	* ```locale``` [string] Not implemented yet, leave empty    <br><br>
* ```close_portfolio(name)``` 
Deletes portfolio? [NOT IMPLEMENTED YET] 
	* ```name``` [string] Name of portfolio to close<br><br>
* ```buy(instrument, portfolio, n_shares)``` 
Opens a new holding position in a portfolio [NOT IMPLEMENTED YET]
	* ```instrument``` [string, yahoo ticker] Intrument to add to portfolio
	* ```portfolio``` [string] Name of portfolio to add holding to
	* ```n_shares``` [int] Number of shares to purchase<br><br>
* ```sell(ìnstrument, portfolio, amount)```
Closes a holding position [NOT IMPLEMENTED YET]
	* ```instrument``` [string] Instrument to sell
	* ```portfolio``` [string] Name of portfolio to close position in 
	* ```n_shares``` [int or ```'all'```] Number of shares to sell<br><br>
* ```get_transactions(portfolio)```
Returns a dataframe with transaction history for a portfolio [NOT IMPLEMENTED YET]
	* ```portfolio``` [string] Name of portfolio

#### Example usage:
```df = guldgruvan.instruments()``` 