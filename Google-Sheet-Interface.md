It is possible to interface with the database through the google sheet **SHEET NAME HERE** on the chalmerscap@gmail.com drive. The sheet has two pages; "portföljer" and "transaktioner". The former one is used to interface with the portfolios whilst the other one is used to interface with the transactions. How to use each of these interfaces are described below. As of writing this the updating system that syncs the interface with guldgruvan is run once every day. For the exact time check the documentation for the updating system.

Note that nothing other than what is described below is to altered in the google sheet document. The updating system is, for example, dependent on the order in which the pages are placed in the bottom action bar, and the column names.

# Portfolio Interface
To interface with the portfolios in guldgruvan one uses the page "portföljer" in **SHEET NAME HERE**, which has the following column structure:
| Column name | Data type | Description |
|:------------|:----------|:-------------|
| id       | int or string| int used to identify portfolio. If set to 'NULL' the given portfolio is inserted into database        |
| namn     | string | Name of portfolio. Need not to be unique, but is preferred to be. |
| likvider  | float  | Available cash in portfolio (SEK). |
| inv.kap.  | float  | Portfolio's invested capital (SEK). |
| dev       | int    | 0 = real portfolio with real money, 1 = fictive portfolio with fictive money. |

Each row in the sheet can have two states:
1. **Mirror state** - in this state the row displays the data available in database. This state is recognized by the value in the `id` column being an integer. Changing the values of a row in this state will not affect the database.
2. **Create state** - this state indicates that the row will create a new portfolio with the provided name and available cash upon next run of the updating system. Note that setting the invested capital to something will not effect the portfolio. This state is recognized by the value in the `id` column being 'NULL'.

The database and the portfolio gsheet interface is synced as a part of the updating process for the portfolio part of the database. The creation of a new portfolio will thus not take affect until the next portfolio part update. Do note that one cannot do transactions within a portfolio before it has been inserted to the database because one does not, on beforehand, know its id.

## Create a New Portfolio
To create a new portfolio in the database fill the next empty row with:
- `id`: NULL
- `name`: a name of your choosing, preferably unique
- `likvider`: amount of initial cash in portfolio
- `inv.kap`: leave empty
- `dev`: 0 if real portfolio with real money, 1 if fictive portfolio with fictive money

The portfolio will then be inserted into the database during the next update of the portfolio part of the database. If something went wrong during the creation the row you declared will be deleted, otherwise the value in the `id` column will become an integer and the invested capital will be set to 0. 

# Holdings Interface
Not yet implemented.

# Transaction Interface
To interface with the transactions in guldgruvan one uses the page "transaktioner" in **SHEET NAME HERE**, which has the following column structure:
| Column name | Data type | Description |
|:------------|:----------|:-------------|
| Portfölj | int | int identifying portfolio. Same as ´id´ in "portföljer" page. |
| Namn | string | Name of instrument that is bought or sold. |
| yahoo-symbol| string | The abbreviation [yahoo](https://finance.yahoo.com/) uses for the instrument. |
| Datum | string | Date of transaction in format : YYYY-mm-dd. |
| Antal | int | Amount of shares bought or sold. |
| Kurs | float | Price at which the transaction was made. |
| Valuta | string | Abbreviation for the currency of the price. |
| Sälj | int | 0 if transaction is buy, 1 if transaction is sell. |

Unlike the interface for the portfolios there is no direct way of knowing if a transaction has been synced with the database directly for this page in the google sheet document. To verify that a given transaction has been synced with the database one needs to compare the available cash in the portfolio containing the given transaction with what it should be after the transaction.

## Making a transaction
To make a transaction one fills each column of the next empty row in page "transaktioner". It is vital not to leave any columns empty since this will cause errors in the updating system. The added transaction is then inserted into the database upon next update of the portfolio part of guldgruvan.

When adding multiple transactions at once you only need to make sure that there are no empty rows between your entries. The old constraint in which the transactions needed to be inserted in chronological order, such that the newest would be placed at the largest row number, is no longer present. That is, one can add transactions to the google sheet in arbitrary order and the updating system will still be happy.

## Cleaning the "transaktioner" page
The "transaktioner" page in **SHEET NAME HERE** is, unlike the "portföljer" page, not a mirror of the database. The updating system does only fetch data from it and does not push data to it. This makes it possible to delete transactions from the "transaktioner" page without them being deleted in the database, given that they have already been synced, of course. Thus, if the page becomes cluttered with lots of transactions one can delete the oldest ones to make it a nicer experience to add new transactions. :rocket: