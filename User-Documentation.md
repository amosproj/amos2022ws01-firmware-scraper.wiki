# Introduction
Welcome to the user's documentation of AMOS firmware scraper. This page is meant to teach you how to use Scraper.

# Building the Application
Please follow our [Building Guide](https://github.com/amosproj/amos2022ws01-firmware-scraper/wiki/Build-Application)

# Configure the Application
Please follow our [Configuration Guide](https://github.com/amosproj/amos2022ws01-firmware-scraper/wiki/Configure-Application)

# Run the Application
Move into the root directory of the folder and run …
> python -m src.core

Core will create DB firmware and table products (if not exist).
Core connects to the DB and starts the scraping session with given Vendors from ```config.json```.
You will see ongoing logging for your selected Vendors.
First, Core scrapes from products on the Vendors websites. Depending on the size of the Vendors and the performance of their corresponding websites, this can take several minutes to several hours.
Then, Core compares scraped products to given products in the Database. 
Lasty, new products will be downloaded by Core into given download directory in ```config.json```.

# Check results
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

# Re-Running the Application

By re-running the Application, all Vendors corresponding to the schedule will be executed and start scraping sequentially. Only new products will be stored in the database and downloaded after.

# With great power comes great responsibilty
Since this open-source projects relies heavily on the Vendor's mood, please do not re-run Core in a relentless manner. 
Downloading every Vendors requires sufficient storage (over 200 GB free storage recommended).

Consequences can include:
* Your IP can be blocked by the Vendor. 
* The Vendor can adjust Website to not allow scraping, so that the project will be stuck in the past.