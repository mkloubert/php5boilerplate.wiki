# php5boilerplate Wiki

## Quick Start Guide

### app.conf

Create a file called `app.conf` in the `sys/conf` folder:

```json
{
  "modules": {
    "var": "CE4EBCB3"
  }
}
```

### .htaccess

Edit the last line of `.htaccess` file in the root directory:

```apache
RewriteRule ^(.*)$ index.php?CE4EBCB3=$1 [QSA,L]
```

### Database configuration

If you want to use a global database, you have to create a file called `main.json` in the `sys/conf/db` folder:

```json
{
  "driver": "Pdo",
  "dsn": "mysql:dbname=myDatabase;host=localhost",
  "username": "dbUser",
  "password": "dbPassword"
}
```

After that you can access the database by using the global `\php5bp::db()` method:

```php
$db = \php5bp::db();

$sql = "SELECT * FROM users;";

$dbResult = $db->query($sql);
               ->execute();
               
foreach ($dbResult as $row) {
    // do things with the current row
}
```

Have a look at [Zend Framework documentation page](http://framework.zend.com/manual/current/en/modules/zend.db.adapter.html) to get more information about adapters and their configurations and how to use them.


