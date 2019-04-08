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
### http_cache_time_proxy
This setting to allows you to define the [s-maxage](https://github.com/joomlatools/joomlatools-framework/pull/266) cache directive. This accepts values in seconds. The default cache time is set to 15 minutes and the shared proxy cache time is set to 2 hours.

Example:
```php
<?php
    return array(
        'http_cache_time_proxy' => 7200 // equivalent to 120 minutes or 2 hours.
    );
?>
```