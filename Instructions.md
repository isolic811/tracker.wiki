# INSTRUCTIONS
1. clone project
2. in terminal run: composer install
3. start postgresql server and configure dabase connection string in .env file
4. run: php bin/console doctrine:database:create
5. run: php bin/console doctrine:migrations:migrate
6. [RECOMENNDED] If you want to use database seeder that sets inital values run:  php bin/console doctrine:fixtures:load




# USING

1. go to localhost/login and log in with one of created users and your tracking begins
2. you can see tracked info on localhost/admin route