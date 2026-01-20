# rector-composer-unused-php-parser-bug-repo

Reproduction steps:
* `make install` - Install all required packages
* `make composer-unused` - With blow up with a fatal exception due to a failing assert
* `./vendor/bin/composer-unused --ansi --configuration=./etc/qa/composer-unused.php` - Only shows warnings 
