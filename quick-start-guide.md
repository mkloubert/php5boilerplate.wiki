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

### Default module

Create a file called `index.php` in the `sys/modules/index` folder:

```php
<?php

namespace MyPage\Modules;

use \php5bp\Modules\ModuleBase;
use \php5bp\Modules\Execution\ContextInterface as ModuleExecutionContext;

class IndexModule extends ModuleBase {
    protected function execute(ModuleExecutionContext $ctx) {
        // this is the code that is executed when the module is called
    }
}
```

Now create a `meta.json` file in the same folder and write the full name of the module's class there:

```json
{
  "class": "\\MyPage\\Modules\\IndexModule"
}
```

### Design

Create the file `index.phtml` in the `sys/views/main` folder:

```php
<!DOCTYPE HTML>
<html>
  <head>
    <title><?= $this->title ?></title>
  </head>

  <body><?= $this->content ?></body>
</html>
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


