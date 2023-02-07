This page presents two easy ways to build the application.

## Installation process (1) git clone

The preferred way to run the application is to use Docker Compose. This option lets you quickly and seamlessly start the application using a single command.

```shell
git clone https://github.com/amosproj/amos2022ws01-firmware-scraper
# or download and unpack .zip amos2022ws01-firmware-scraper-main
cd amos2022ws01-firmware-scraper
./install.sh

# Make sure MySQL server is running
# On macOS
sudo launchctl load -F /Library/LaunchDaemons/com.oracle.oss.mysql.mysqld.plist
# On Linux
/etc/init.d/mysqld start

export MYSQL_USER=<your username>
export MYSQL_PASSWORD=<your password>

Add your username and password to the src/config.json:
{
  "database": {
    "user": USERNAME,
    "password": PASSWORD
  },

Start the scraper via:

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