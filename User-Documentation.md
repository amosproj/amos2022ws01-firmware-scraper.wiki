Welcome to the user documentation of AMOS firmware scraper. This page is meant to teach you how to use the application.

For learning how to build the application, please refer to the [build documentation](https://github.com/amosproj/amos2022ws01-firmware-scraper/wiki/Build-Application).

# Configure the application

In the `src` folder you will find the configuration file `config.json`. This file is meant to define user input data.

## General parameters

`config.json` supports the following general parameters:

```
"database": {
  "user": "user", 
  "password": "password" 
},
"download_dir": "./download_dir" 
"max_products": 5 
"log_level": "DEBUG" 
```

Instead of providing your MySQL credentials in the configuration file, you may alternatively use the environment variables `MYSQL_USER` and `MYSQL_PASSWORD`. These environment variables take precedence over the values defined in the configuration file.

If `download_dir` is not set, firmware images will be downloaded into `./downloads` of the project's root.

`max_products` limits the number of firmware products each vendor will scrape until aborting the scraping operation. This is meant for testing purposes as scraping all firmware of a vendor can be very time consuming.

`log_level` defines the logging level used for console output. You may choose between these values:

```
["DEBUG", "INFO", "IMPORTANT", "WARNING", "ERROR", "CRITICAL"]
```

## Vendor-specific parameters

The configuration file also contains a list of all vendors that are supposed be scheduled for scraping. Per default, `config.json` lists all vendors currently supported.

These are the parameters of a single vendor:
```
"vendors": [
  {
      "name": "ABB", 
      "class_name": "ABBScraper", 
      "active": true, 
      "interval": "0", 
      "last_update": "2023-02-01",    # (yyyy-mm-dd)
      "next_update": "2023-02-01",    # (yyyy-mm-dd)
      "max_products": 10              # use null to inherit default 
  }, 
  #...
```
For users, the parameters `active`, `interval` and `max_products` are of special interest. `active` provides a switch for deactivating vendors without removing their parameters from `config.json`. `interval` defines in how many days a vendor will be rescheduled for scraping after a successful run. When set, `max_products` overwrites the default defined by the general parameter.

`name` and `class_name` are predefined and should normally not be changed. `last_update` and `next_update` are automatically updated by the application.


# Run the application

You can run the application natively by navigating into the root directory of the project and running
```
python -m src.core
```


Alternatively, you can run the application with Docker by navigating into the root directory of the project and running 
```
docker-compose up --build
```

The application will initialize the database, load general parameters and the vendors to be scheduled from the configuration file `config.json` and start the scraping. You can see the incoming scraped firmware in the logs.
<img width="1443" alt="image" src="https://user-images.githubusercontent.com/57219730/217381669-79c146d6-3e67-4ad4-9562-f05bb393b6bb.png">
Depending on the amount of firmware provided by the vendors and the performance of their corresponding websites, this can take many hours. 

After scraping, the download function will iterate over all vendors of this run and, based on the scraped download link, download firmware images into the directory given in ```config.json```. 
<img width="1504" alt="image" src="https://user-images.githubusercontent.com/57219730/217381825-c947f646-312e-4447-8664-4c02f59a0b5d.png">
Downloading firmware from all vendors requires sufficient storage (over 200 GB free storage recommended).

## Check results
Results are written into the table `products` of the MySQL database `firmware`.

For example, try
```
mysql> SELECT count(*), manufacturer FROM products GROUP BY manufacturer;
│+----------+--------------+
│| count(*) | manufacturer |
│+----------+--------------+
│|      301 | foscam       |
│+----------+--------------+
```

## Re-running the application
By re-running the application, all vendors corresponding to the schedule will be executed and start scraping sequentially. Only new products will be stored in the database and downloaded afterwards. Since this open-source projects relies heavily on the vendors' mood, please do not re-run it in a relentless manner. 


# Known issues
- Vendor's website is not available or not performant enough, leading to timeouts (scraping can be rescheduled)
- Vendor's website may change over time, causing the specific vendor module to be outdated
- Vendors can identify the scraping attempt and block your IP or apply other technical measures to prevent scraping 
- Depending on your region, scrape results may vary  
