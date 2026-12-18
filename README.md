# SEC-Filings-Extractor-with-Claude-Front-End

I developed a program that allows users to recieve a financial summary using relavent and important financial data from a company's most recent filing.
The program works by finding the EV/EBITDA ratio, which is a valuation multiple that shows how many times a company's annual operating earnings (EBTIDA) you'd pay to buy the entire business (EV).

The program does this by API calling the SEC Agency's website, navigating the json data structure, finding the most recent 10k Filing, and extracting the required data to build the EBITDA.
Then, the program calculates the Enterprise Value (EV) by pulling the respective company's Market Cap, Debt, and Cash, using a Yahoo Finance data scraper (yfinance library).


Additionally, I have added a Claude API, which helps users by acting as a translater between plain english and the python code:

1. The User asks Claude: "Give me a financial summary of Apple".
2. Claude replies "run get_financial_summary with ticker AAPL".
3. The code runs that function and pulls the SEC data
4. The code sends the result back to Claude, which writes the summary.
