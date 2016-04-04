# Installation

* Raspberry PI

 There is a Setup script on [Gist](https://gist.github.com/kratostav/475dfb2344967bac6e9a2860472081e9). With this the Web-service could easy be installed on a clean new Raspian installation.

* Manual Installation

Manual Installation is very easy and straight forward. You need to have 

\*Apache 2 or Nginx
\* MySQL/MariaDB
\* PHP >= 5.4
\* MCrypt PHP Extension
\* PHP JSON extension
\* Composer

`#Clone the Project
git clone https://github.com/kratostav/Esp8266Weather.git`      

Create .env file for your Server Config.         
Use .env.example for help      
      
`cd ESP8266WEather`        
`composer install`
`chown -R www-data:www-data ../ESP8266WEather`
`php artisan key:generate`
`php artisan migrate --env local -n`
`php artisan db:seed --env local -n`          
`php artisan data:fakelastxdays -q`            
`php artisan data:accumulate -q`         
`php artisan data:clean -q`

create the cronjob

`crontab -l | { cat; echo "* * * * * php /your/directory/ESP8266WEather/artisan schedule:run >> /dev/null 2>&1"; } | crontab -`

And your done