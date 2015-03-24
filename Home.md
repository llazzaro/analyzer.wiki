# Welcome
analyzer is a pure Python library & utility for real time stock data collection, analyzing and backtesting.

code taken from https://code.google.com/p/ultra-finance/

# Design

We try to keep the structure flat. Most modules are independent and can be executed easily.

* Backtesting: validates trading strategies with historical quotes/ticks. Backtesting is functional completed now. 
![](http://imageshack.com/a/img661/4607/xXKYHi.jpg)

* Python TA-Lib: pure python library that process financial data. This component is still in design.
* Stock picker: Based on real data and user defined filter, this component will rank/pick the stocks.
* DAM(data access model): provides general API for quote/tick/financials access. see https://github.com/llazzaro/analyzerdam

