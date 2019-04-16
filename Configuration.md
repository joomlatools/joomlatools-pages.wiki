Joomlatools Pages lets you create a config file where you can define settings for caching, metadata, and more.

## Creating your configuration file
The first step is to create a file called `config.php` in the root of your pages directory. In this file, place the following:
```php
<?php
    return array(
        // Your configuration settings go here
    );
?>
```
Now that you have created your configuration file, you can go ahead and add the settings you need.

## Configuration settings
### Caching
#### http_cache_time
This setting to allows you to define the `max-age` cache directive. This accepts values in seconds. The default cache time is set to 15 minutes.

> The max-age directive states the maximum amount of time in seconds that fetched responses are allowed to be used again (from the time when a request is made). For instance, “max-age=900” indicates that an asset can be reused (remains in the browser cache) for the next 900 seconds.

Example:
```php
<?php
    return array(
        'http_cache_time' => 900 // equivalent to 15 minutes o
    );
?>
````
#### http_cache_time_proxy

This setting to allows you to define the `s-maxage`cache directive. This accepts values in seconds. The default proxy cache time is set to 120 minutes or 2 hours.

> The “s-” stands for shared as in “shared cache”. This directive is explicitly for CDNs among other intermediary caches. This directive overrides the max-age directive and expires header field when present.

Example:
```php
<?php
    return array(
        'http_cache_time_proxy' => 7200 // equivalent to 120 minutes or 2 hours.
    );
?>
```