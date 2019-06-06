Joomlatools Pages lets you create a config file where you can define settings for caching, metadata, and more.

## Creating a configuration file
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
Example:
```php
<?php
return array(
    //Http Caching
    'http_cache'            => DEBUG ? false : true,
    'http_cache_path'       => JPATH_ROOT.'/joomlatools-pages/cache',
    'http_cache_time'       => 900, // 15 minutes
    'http_cache_time_proxy' => 60*60*24, // 1 day 

    //Page caching
    'page_cache'            => DEBUG ? false : true,
    'page_cache_time'       => 60*60*24, // 1 day
    'page_cache_path'       => JPATH_ROOT.'/joomlatools-pages/cache',

     //Data caching
    'data_cache'            => DEBUG ? false : true,
    'data_cache_time'       => 60*60*24, // 1 day
    'data_cache_path'       => JPATH_ROOT.'/joomlatools-pages/cache',

    //Remote caching
    'remote_cache'          => DEBUG ? false : true,
    'remote_cache_time'     => 60*60*24, // 1 day
    'remote_cache_path'     => JPATH_ROOT.'/joomlatools-pages/cache',

    //Template caching
    'template_cache'        => DEBUG ? false : true,
    'template_cache_path'   => JPATH_ADMINISTRATOR.'/cache/koowa.templates',

    'collections' => [
        'pages' => [
            'state' => ['level' => 1, 'visible' => true]
        ],
        'repositories' => [
            'source' => 'webservice?url=https://api.github.com/path/to/repo',
        ]
    ],

    'metadata' => [
        'og:site_name' => 'My Site',
        'og:image'     => '/images/layout/card.jpg',
        'twitter:site' => '@mysite',
        'twitter:card' => 'summary_large_image',
        'fb:pages'     => '12341245437655'
     ]
);
```

### Http Caching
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