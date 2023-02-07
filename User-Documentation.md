# Introduction
Welcome to the user's documentation of AMOS firmware scraper. This page is meant to teach you how to use Scraper.

# Building the Application
Please follow our [Building Guide](https://github.com/amosproj/amos2022ws01-firmware-scraper/wiki/Building-the-application)

# Run the Application
> python -m src.core

This will start the scraping session.
You will see ongoing logging.

# Stored results
Results are written in the MySQL Database "firmware".
The table "products" has you scraped data stored.
For example
```
mysql> select count(*), manufacturer  from products group by manufacturer;
│+----------+--------------+
│| count(*) | manufacturer |
│+----------+--------------+
│|      301 | foscam       |
│+----------+--------------+

```
# Downloaded firmware
After finished scraping, the Download function of Core.py iterates over all Vendors of this run and downloads firmwares based on the scraped download link.

Download Path can be set in the ```src/config.json```file. 
Otherwise it defaults to ```./downloads``` in the root directory

Downloading every Vendors requires sufficient storage (over 200 GB free storage recommended).

# With great power comes great responsibilty
Since this open-source projects relies heavily on the Vendor's mood, please do not re-run Core.py in a relentless manner. 

Consequences can include:
* Your IP can be blocked by the Vendor. 
* The Vendor can adjust Website to not allow scraping, so that the project will be stuck in the past.