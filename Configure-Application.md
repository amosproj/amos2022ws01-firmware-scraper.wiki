# How to set schedules, max_products, what do the column mean etc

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


# How to add new Vendors
create a Vendors.py in src/Vendor

touch init.py in that folder (create empty init.py file in same folder)

add your Vendor in src/__init__.py accordingly 

add your Vendor into the src/config.json file