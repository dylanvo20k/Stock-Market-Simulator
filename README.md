# Stock Market Simulator

A Java program for managing stock portfolios with real historical prices. You record purchases on past dates and sell shares out of them, then look up what a portfolio held and what it was worth on a given date. Daily closing prices come from the [Alpha Vantage](https://www.alphavantage.co/) API. There is a text interface and a Swing GUI, organized as model-view-controller.

Written by Dylan Vo and Ethan Zhang as a team project for an object-oriented design course (June 2024).

## Features

Text interface:

- Create portfolios by client name and keep several in memory at once.
- Buy and sell shares of a stock on a given date.
- Get a portfolio's total value, its composition (shares per stock), and its value per stock on a date.
- Get the moving average and crossovers for a stock, and its percent gain or loss between two dates.
- Rebalance a portfolio to target percentage weights (doesn't work; see Known issues).
- Draw an asterisk bar chart of portfolio value over a date range, sampled daily, weekly, monthly, or yearly depending on its length.
- Save a portfolio to a text file and load it back.

GUI: one portfolio at a time, with buttons to create it, buy and sell, query its value or composition on a date, and save or load it through a file dialog. Screenshots are in `res/GUI Screenshots/`.

A saved portfolio is plain text: a `clientName:<name>` line, then one `TICKER,company,YYYY-MM-DD,quantity` line per purchase.

## Code layout

- `src/ProgramRunner.java`: entry point. No arguments starts the GUI; `-text` starts the text interface.
- `src/model/`: `Portfolio`, `StockInfo` (one purchase), `PortfolioManager` (moving average, crossovers, gain or loss, price lookups), and `AlphaVantageAPI` (downloads daily prices as CSV).
- `src/view/`: `ViewStocks` (text menus) and `GuiView` (the Swing window).
- `src/controller/`: `StockController` (text interface) and `GuiController` (GUI button handlers).
- `test/`: JUnit 4 tests.
- `res/`: class diagram, GUI screenshots, and the original project notes.

Each package has interfaces next to its classes (`IModel`, `IPortfolio`, `IView`, `IController`, ...). The mocks the tests use (`MockModel`, `MockViewStocks`, ...) are in `src/` too.

## Build and run

Needs JDK 11 or newer. The program reads its Alpha Vantage API key from the `ALPHAVANTAGE_API_KEY` environment variable when it fetches prices. A free key is available from [Alpha Vantage](https://www.alphavantage.co/), but price lookups need a premium key (see Known issues).

```sh
export ALPHAVANTAGE_API_KEY=your-key
javac -d out $(find src -name '*.java')
java -cp out ProgramRunner          # GUI
java -cp out ProgramRunner -text    # text interface
```

`res/SETUP-README.txt` walks through both interfaces step by step. It starts the program from the original submission jar, which is no longer in the repo; the commands above do the same thing.

Tests use JUnit 4.13, with no build tool setup. `PortfolioManagerTest` and `StockInfoTest` call the live API, so they need a premium key and network access. `StockControllerTest` expects an older main menu and fails, as do the three `...WithIOException` tests in `PortfolioManagerTest`.

## Known issues

- Price requests ask for the full daily history (`outputsize=full`), which Alpha Vantage serves only to premium keys. With a free key, value queries, gain or loss, rebalancing, charts, and GUI purchases fail, and moving averages come out 0.
- Tickers must be exactly four capital letters (`AAPL`, `GOOG`), and text-interface inputs (client, company, and file names) can't contain spaces.
- Weekends and market holidays have no closing price, so queries on those dates fail. Charts can land on them too (yearly charts sample January 1), and in the text interface a failed chart ends the program.
- A sale reduces the purchases it comes out of instead of being recorded on its date, so holdings and values before the sale drop too.
- Rebalancing never completes: it creates purchases without a company name, which `Portfolio.addStock` rejects.
- The moving average divides by calendar days rather than trading days, which skews it and the crossover check.
