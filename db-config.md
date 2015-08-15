# php5boilerplate Wiki

## db/main

Global database configuration.

### Examples

The following examples use a file called `main.json`.

Have a look at [Zend Framework documentation page](http://framework.zend.com/manual/current/en/modules/zend.db.adapter.html) to get more information about adapters and their configurations and how to use them.

#### MySQL

```json
{
  "driver": "Pdo",
  "dsn": "mysql:dbname=myDatabase;host=localhost",
  "username": "dbUser",
  "password": "dbPassword"
}
```

