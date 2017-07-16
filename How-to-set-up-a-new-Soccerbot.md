## Download all requirements
Go to the projects root folder and run `composer install`

## Register a new Telegram bot
Contact the [Telegram Botfather](https://telegram.me/botfather) and create a new Bot. Note the username you chose and the generated API token. The API token looks like this: `112233445:AABBCCDDEEFFGGHHIIJJKKLLMMNNOOPPQQR`

## Get an football-data.org API key
Currently the Soccerbot only works with data provided by football-data.org. Go to http://api.football-data.org/register and get an api key.

## Create the api_config.php
Copy the `res/conf/api_config.php.dist` to `res/conf/api_config.php` and fill in the API tokens you just acquired. Set the `'FOOTBALL_DATA_ROOT_URL'` to the season you want to follow. `http://api.football-data.org/v1/soccerseasons/424` is the URL for the 2016 EURO.

## Set up propel
Copy `res/conf/propel.yml.dist` to `res/conf/propel.yml` and configure as you need. If you are fine with using a sqlite database the shipped propel.yml.dist should be working fine. You just have to create an empty database at `res/db/soccerbot.sq3` [like this](http://stackoverflow.com/a/20156030): `sqlite3 res/db/soccerbot.sq3 "create table aTable(field1 int); drop table aTable;"`

Run the following commands:
- `cli/propel config:convert`
- `cli/propel sql:build`
- `cli/propel sql:insert`

## run the bot
run the bot like this: `cli/tippi_bot.php`
