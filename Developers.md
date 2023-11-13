## Environment

- developed in PHP 8 / [Symfony 6](https://symfony.com/) - see full rquirements in [composer.json](https://github.com/maciejzgadzaj/strava-route-explorer/blob/master/composer.json)
- list of external APIs used is [here](Credits#APIs)


## Source code

Full source code is available on GitHub at [https://github.com/maciejzgadzaj/strava-route-explorer](https://github.com/maciejzgadzaj/strava-route-explorer)

## Installation

```
git clone git@github.com:maciejzgadzaj/strava-route-explorer.git strava-route-explorer
cd strava-route-explorer

# Resolve and install dependencies:
composer install

# Setup the .env file and configure database, Strava and MapQuest API access details:
cp .env .env.local
vim .env.local

# Create database and schema:
php bin/console doctrine:database:create
php bin/console doctrine:database:create --connection=geonames
php bin/console doctrine:schema:update --force
```