## Manual Installation


Clone the repository project:

    $ git clone git@github.com:renandanton/gateway-api.git

Enter in project directory,

    $ cd gateway-api

And then execute:

    $ npm install

Now, change mysql configuration file  in ***config/adpters/mysql.js***:

``` javascript
var mysqlOptions = {
  host: 'mysql',
  port: 3306,
  user: 'root',
  password: 'root',
  database: 'my_database'
};
```
Do same thing in redis configuration file in ***config/adapters/redis.js ***

``` javascript
var redisOptions = {
  host: 'redis',
  port: 6379
};
```

and finally run the web server:

    $ npm start