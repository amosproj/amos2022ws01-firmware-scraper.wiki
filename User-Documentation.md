# Introduction
Welcome to the user's documentation of AMOS firmware scraper. This page is meant to teach you how to use Scraper.

# Building the Application
This page presents two easy ways to build the application.

## Installation process (1) git clone

The install.sh for Ubuntu checks if there is a python, mysql installation on your computer and installs it if necessary.

```shell
git clone https://github.com/amosproj/amos2022ws01-firmware-scraper
# or download and unpack .zip amos2022ws01-firmware-scraper-main
cd amos2022ws01-firmware-scraper
./install.sh

# Make sure MySQL server is running
sudo systemctl start mysql.service

```
Add your username and password to the src/config.json:
```
{
  "database": {
    "user": USERNAME,
    "password": PASSWORD
  },
```

The install.sh for Ubuntu checks if there is a python, mysql installation on your computer and install is if necessary.
Start the scraper via:
```
python -m src.core
```



## Alternative Installation Process (2) Docker 
```shell
git clone https://github.com/amosproj/amos2022ws01-firmware-scraper
#or download and unpack .zip mos2022ws01-firmware-scraper-main
cd amos2022ws01-firmware-scraper
docker-compose up --build
```
**Requirements**: docker should be installed on your machine.

# Configure the Application

# Application configuration in config.json

In the src/ folder you will find our configuration file: config.json

```
"download_dir": "./downloads"
"max_products": 5
"log_level": "DEBUG"
```
choose log_level between

```
["DEBUG", "INFO", "IMPORTANT", "WARNING", "ERROR", "CRITICAL"]
```

This config json als contains and a list of vendors.
Example:
```
{
      "name": "ABB", # name of Vendor
      "class_name": "ABBScraper", # name of Scraper Class
      "active": true, # scrape or not scrape
      "interval": "0", #  days as int
      "last_update": "2023-02-01", # last run as yyyy-mm-dd
      "next_update": "2023-02-01", # next run as yyyy-mm-dd
      "max_products": null # limit products to scrape as int
}
```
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