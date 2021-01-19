Welcome to the msdownloader wiki!

## What is MSDownloader

MSDownloader is a python script mainly focused on downloading the latest closing prices for investment funds from Morningstar

## History of the project

Since I started to track my finances with double-entry bookkeeping and hledger, I had the need to download and update closing prices for my personal investment. I invest money in a variety of ways, but the main one is investment funds. Although there is a list of possible solutions for downloading share prices, there are not many for funds. The few scripts available use the scraping approach which I do not like. 
Scraping is not always stable, slow and can be prone to error. The best approach is using APIs.
Nonetheless, the number of free APIs for finance data is a short list and all of them focuses on share prices and currency exchanges. Most of them also have a cap on number of calls per period (either days or months) that can be easily reached if you have 20 securities and download prices on daily basis.

With that in mind, only a selected range of big financial data providers could solve the problem. 
Having evaluated the Financial Times, Bloomberg, and Morningstar, I decided to use the last one.
The first two have APIs, but you must pay (a lot of money) for access. Their public website uses GraphQL and it's developed in a very good way so you cannot easily grab the public connection for a couple of calls.
Morningstar offered more options. They have APIs, a decent documentation in the developer portal, and you can source the access token valid for a set of calls from their website. Essentially, the website uses the same API service they sell, self-generating an access token every-time you access it and calling the backend.

I recycled the same solution for the script which can place a single call for downloading up to 100 securities. Because the script does not scrape and retrieve multiple securities in a single call is several times faster and more stable than a scraper.
