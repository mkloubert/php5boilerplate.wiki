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

Defines if page runs in debug mode `(true)` or not `(false)`. The default value is `(false)`.

```json
{
  "debug": true
}
```

The value can be checked by using the `isDebug()` method of the `\php5bp` class.

```php
if (\php5bp::isDebug()) {
    echo "Debug mode";
}
else {
    echo "Not in debug mode.";
}
```

### dirs

Defines folders the application should use.

#### temp

Defines the directory the application should use for temporary files. The default value is the system's temp folder.

```json
{
  "dirs": {
    "temp": "D:\\my_temp\\folder"
  }
}
```

### modules

Configures the general behavior of modules.

#### actions

Defines the general behavior of module actions.

##### source

Defines where the system has to look for the action name.

Allowed values are:

| Name  | Description  |
| ------------- | ------------- |
| cookies   | [$_COOKIE](http://php.net/manual/en/reserved.variables.cookies.php)  |
| environment   | [$_ENV](http://php.net/manual/en/reserved.variables.environment.php)  |
| files   | [$_FILES](http://php.net/manual/en/reserved.variables.files.php)  |
| get   | [$_GET](http://php.net/manual/en/reserved.variables.get.php)  |
| headers   | HTTP request header  |
| post   | [$_POST](http://php.net/manual/en/reserved.variables.post.php)  |
| request   | [$_REQUEST](http://php.net/manual/en/reserved.variables.request.php)  |
| session   | [$_SESSION](http://php.net/manual/en/reserved.variables.session.php)  |
| server   | [$_SERVER](http://php.net/manual/en/reserved.variables.server.php)  |
| vars   | Execution context  |

Look in `$_POST` array only:

```json
{
  "modules": {
    "actions": {
      "source": "post"
    }
  }
}
```

Look in `$_GET` and than in `$_POST` array:

```json
{
  "modules": {
    "actions": {
      "source": ["get", "post"]
    }
  }
}
```

Another way to do this (but not recommended):

```json
{
  "modules": {
    "actions": {
      "source": "get;post"
    }
  }
}
```

##### var

The name of the variable that contains the name of a module action.

```json
{
  "modules": {
    "actions": {
      "var": "myActionVar"
    }
  }
}
```

In that example you have to submit the action name to the `myActionVar` variable: `/mymodule?myActionVar=myaction`
