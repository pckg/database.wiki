Pckg/database provides simple ORM for PDO, MySQL and Faker. Organize your code to records, entities, repositories, define data relations, handle changes with events and many more.

# Installation
For standalone usage simply require pckg/database in composer.

    $ composer require pckg/database

# Dependencies
Package depends on several composer packages:
 - pckg/concept - dependency injection
 - pckg/collection - implementation for data collections
 - pckg/framework - exceptions, locale, cache, response and router
 - maximebf/debugbar - optional - for better debugging experience on frontend when developing web applications 
 - fzaninotto/faker - optional - for automatic tests and dummy data retrieval

# Tests
Test can be run with codeception

    $ cp ./codeception.sample.yml ./codeception.yml
    $ codecept run