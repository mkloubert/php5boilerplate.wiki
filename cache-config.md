# php5boilerplate Wiki

## cache/main

Global cache configuration.

### Examples

The following examples use a file called `main.json`.

Have a look at [Zend Framework documentation page](http://framework.zend.com/manual/current/en/modules/zend.cache.storage.adapter.html) to get more information about storage adapters and their configurations and how to use them.

#### memcached

```json
{
  "adapter": {
    "name": "memcached",
    "options": {
      "ttl": 7200,
      "namespace": "myPage",
      "servers": [
        ["127.0.0.1", 11211]
      ],
      "liboptions": {
        "COMPRESSION": true,
        "binary_protocol": true,
        "no_block": true
      }
    }
  },
  "plugins": {
    "exception_handler": {
      "throw_exceptions": false
    }
  }
}
```

