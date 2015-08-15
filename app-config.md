# php5boilerplate Wiki

## app

Example for an extended *app.json* file:

```json
{
  "debug": true,
  "dirs": {
    "temp": "./sys/tmp"
  },
  "modules": {
    "actions": {
        "source": ["post", "request", "get"],
        "var": "action"
    },
    "default": "index",
    "meta": {
      "provider": "\\php5bp\\Modules\\Meta\\Provider"
    },
    "methods": {
      "render": "render",
      "updateContext": "updateContext"
    },
    "var": "CE4EBCB3"
  },
  "views": {
    "default": "main",
    "json": "json",
    "null": "null"
  }
}
```

### debug

Defines if page runs in debug mode (true) or not (false).

```json
{
  "debug": true
}
```

The value can be checked by using the **isDebug()** method of the **\php5bp class**.

```php
if (\php5bp::isDebug()) {
    echo "Debug mode";
}
else {
    echo "Not in debug mode.";
}
```

