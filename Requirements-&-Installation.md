## Server requirements

* Web server (Apache/nginx/...)
* PHP >= 5.5.9 (Based on Lumen requirements)
    * OpenSSL PHP Extension
    * Mbstring PHP Extension
    * Tokenizer PHP Extension
    * [composer](https://getcomposer.org/)
* node
    * npm (@3.x-dev should be supported for the adventurous)
    * gulp (for the ease of use)
* Optional:
    * High performance cache: Memcached / Redis
        * [Make sure dependencies are met, redis requires extra composer require steps](http://lumen.laravel.com/docs/cache#configuration)

_(For vagrant users [the Laravel Homestead box](http://laravel.com/docs/homestead) works great and configuration defaults are set to work with Homestead)_

## Installation

* `git clone` the repository
* Install dependencies
    * `composer install`
    * `npm install`
* Copy environment configuration `.env.example` -> `.env` and set to your preferred settings
    * `APP_ENV` = `local` for development, `production` for production
    * `APP_DEBUG` = false on production
    * `APP_KEY` = Generate a random 32 character string for this
    * `DB_*` Not used as of now.
    * `CACHE_DRIVER` `SESSION_DRIVER` - Find preferred from config files: [cache](https://github.com/laravel/lumen-framework/blob/5.1/config/cache.php#L31-57), [session](https://github.com/laravel/lumen-framework/blob/5.1/config/session.php#L14-15)
    * `QUEUE_DRIVER` Not used
    * `RIOT_*` - Riot config
    * `GULP_WATCH_POLLING` - Use polling for gulp.watch (required for windows host on vagrant virtual machine)
* Configure web server to serve the public folder
* Make sure `storage` folder is writeable by web/php server user (linux mainly)

## Building frontend

* Development mode:
    * `gulp` (note: automatically starts watching, if you don't want that `gulp build:development`)
* Production mode
    * `gulp build:production`