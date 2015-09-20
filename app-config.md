# php5boilerplate Wiki

## app

Global application configuration.

Example for an extended `app.json` file:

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

Defines where the system has to look for the action name. The default value is `request`.

Allowed values are:

| Name  | Description  |
| ------------- | ------------- |
| cookies   | [$_COOKIE](http://php.net/manual/en/reserved.variables.cookies.php)  |
| environment   | [$_ENV](http://php.net/manual/en/reserved.variables.environment.php)  |
| files   | [$_FILES](http://php.net/manual/en/reserved.variables.files.php)  |
| get   | [$_GET](http://php.net/manual/en/reserved.variables.get.php)  |
| globals   | Global application variable (not from [$GLOBALS](http://php.net/manual/en/reserved.variables.globals.php)!)  |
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

The name of the variable that contains the name of a module action. The default value is `action`.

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

#### default

Defines the name of the default module. The default value is `index`.

#### meta

Configures behavior of module meta data.

##### provider

Defines the class that provides the meta data for a module. The default class is `\php5bp\Modules\Meta\Provider`.

You can define your own class, for example if you want to read the data from database instead from a config file.

First you have to define a class that is inherited from `\php5bp\Modules\Meta\ProviderInterface` interface.

```php
<?php

namespace MyPage\Modules\Meta;

class MyMetaProvider implements \php5bp\Modules\Meta\ProviderInterface {
    public function getModuleMetaByName($moduleName) {
        // return a PHP array that contains the meta data
    }
}
```

In that example the code has to be stored in a file called `system/classes/MyPage/Modules/Meta/MyMetaProvider.php`.

In the configuration file you have to define the follwoing value:

```json
{
  "modules": {
    "meta": {
      "provider": "\\MyPage\\Modules\\Meta\\MyMetaProvider"
    }
  }
}
```

#### methods

Defines the methods for common module actions (all methods have to be public and non-static):

| Name  | Description  |
| ------------- | ------------- |
| render   | Executes the module and renders it output. The default value is `render`.  |
| updateContext   | Is used by the application to submit the (new) module context. Such a method is not required. If it does not exist, it is not called. The default value is `updateContext`.  |
If we define the values in the follwing example:

```json
{
  "modules": {
    "methods": {
      "render": "myRenderMethod",
      "updateContext": "myUpdateContextMethod"
    }
  }
}
```

The module class has to contain the method `myRenderMethod` and (if you want) `myUpdateContextMethod`:

```php
<?php

namespace MyPage\Modules;

use \php5bp\Modules\ContextInterface as ModuleContext;

class MyModule {
    public function myRenderMethod() {
        \ob_start();
        try {
            // TODO

            return \ob_get_contents();
        }
        catch (\Exception $ex) {
            return $ex;
        }
        finally {
            \ob_end_clean();
        }
    }

    public function myUpdateContextMethod(ModuleContext $ctx) {
        // ...
    }
}
```

#### var

Defines the variable that should contain used for the module name.

If you want define an own variable:

```json
{
  "modules": {
    "var": "myModuleVar"
  }
}
```

You have to edit the following rule in the `.htaccess` file (should be last line):

```apache
RewriteRule ^(.*)$ index.php?myModuleVar=$1 [QSA,L]
```

### views

Defines the common views in the `sys/views` folder.

```json
{
  "views": {
    "default": "main",
    "json": "json",
    "null": "null"
  }
}
```

| Name  | Description  |
| ------------- | ------------- |
| default   | The name of the default view. The default value is `main`.  |
| json   | Is used to output content as JSON string. The default value is `json`.  |
| null   | Is used to supress the output of content. The default value is `null`.  |

