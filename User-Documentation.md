Welcome to the user's documentation of AMOS firmware scraper. This page is meant to teach you how to use the scraper.

For learning how to build the application, please refer to the [build documentation](https://github.com/amosproj/amos2022ws01-firmware-scraper/wiki/Build-Application).

# Configure the application

In the `src` folder you will find the configuration file `config.json`. This file is meant to define user input data.

## General parameters

`config.json` supports the following general parameters:

```
"database": {
  "user": "user", # (string)
  "password": "password" # (string)
},
"download_dir": "./downloads" # (string)
"max_products": 5 # (int)
"log_level": "DEBUG" # (string)
```

Instead of providing your MySQL credentials in the configuration file, you may alternatively use the environment variables `MYSQL_USER` and `MYSQL_PASSWORD`. These environment variables take precedence over the values defined in the configuration file.

`max_products` limits the number of firmware products each vendor will scrape until aborting the scraping operation. This is meant for testing purposes as scraping all firmware of a vendor can be very time consuming.

`log_level` defines the logging level used for console output. You may choose between these values:

```
["DEBUG", "INFO", "IMPORTANT", "WARNING", "ERROR", "CRITICAL"]
```

## Vendor-specific parameters

The configuration file also contains a list of all vendors that are shall be scheduled for scraping. Per default, `config.json` lists all vendors currently supported.

These are the parameters of a single vendor:
```
"vendors": [
  {
      "name": "ABB", # name of vendor
      "class_name": "ABBScraper", # name of scraper class
      "active": true, # (boolean)
      "interval": "0", # in days (int)
      "last_update": "2023-02-01", # last run (string: yyyy-mm-dd)
      "next_update": "2023-02-01", # next run (string: yyyy-mm-dd)
      "max_products": 10 # use null to inherit default (int)
  }, 
  #...
```
As a user, the parameters `active`, `interval` and `max_products` are of special interest. `active` provides a switch for deactivating vendors without removing their parameters from `config.json`. `interval` defines when a vendor 


# Run the application

You can run the Application on Docker with 
```
docker-compose up --build
```

You can run the Application locally with Python with 
```python -m src.core```

The Application will initialize the Database, load the Configuration config.json and start the scraping.
(Screenshot)

You can see the incoming scraped in the logs
(Scnreenso)

and first results in the mysql database 
(screenshot)

after scraping, which takes differenz amount of time per vendor, you can see downloading files
(screenshot)

# Re-Running the Application
By re-running the Application, all Vendors on the schedule will be executed and start scraping sequentially.
Only *new* products will be stored in the database and downloaded.


# Known Issues
- Vendors can block your IP
- Vendors can block this Script
- Vendors Website not available, not performant enough
- Vendors Website 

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