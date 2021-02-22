Joomlatools Pages gives you a lot of flexibility to customize how it builds your pages. These options can be specified in a `/config.php` file placed in your root directory. The config file defines settings for caching, metadata, and more...

#### Table of Contents
- [Caching Options](#caching-options)
- [Page Options](#page-options)
- [Collection Options](#collection-options)
- [Routing Options](#routing-options)

## Creating a configuration file
The first step is to create a file named `config.php` in the root of your pages directory. In this file, place the following:
```php
<?php
    return array(
        // Your configuration settings go here
    );
?>
```
Now that you have created your configuration file, you can go ahead and add the settings you need.

## Example configuration settings

```php
<?php
return array(
    //Http Caching
    'http_cache'               => false,
    'http_cache_path'          => JPATH_ROOT.'/joomlatools-pages/cache',
    'http_cache_time'          => false,
    'http_cache_time_browser'  => null,
    'http_cache_validation'      => true,
    'http_cache_control'         => array(),
    'http_cache_control_private' => array('private', 'no-cache'),

    //Static caching
    'http_static_cache'         => getenv('PAGES_STATIC_ROOT') ? true : false,
    'http_static_cache_path'    => getenv('PAGES_STATIC_ROOT') ? getenv('PAGES_STATIC_ROOT') : false,

    //Page caching
    'page_cache'            => true,
    'page_cache_path'       => JPATH_ROOT.'/joomlatools-pages/cache/pages',
    'data_cache_validation' => true,

    //Data caching
    'data_cache'            => true,
    'data_cache_path'       => JPATH_ROOT.'/joomlatools-pages/cache/data',
    'data_cache_validation' => true,
    'data_namespaces'       => array(),

    //Remote caching
    'http_resource_cache'        => JFactory::getConfig()->get('caching'),
    'http_resource_cache_path'   => JPATH_ROOT.'/joomlatools-pages/cache/resources',
    'http_resource_cache_debug'  => JDEBUG ? false : true,

    //Template caching
    'template_cache'        => JDEBUG ? false : true,
    'template_cache_path'   => JPATH_ROOT.'/joomlatools-pages/cache/templates',
    'template_cache_validation' => true,

    //Named Collections
    'collections' => [
        'pages' => [
            'state' => ['level' => 1, 'visible' => true]
        ],
        'repositories' => [
            'source' => 'webservice?url=https://api.github.com/path/to/repo',
        ]
    ],

    //Page configuration

    'page' => [

        'metadata' => [
            'og:site_name' => 'My Site',
            'og:image'     => '/images/layout/card.jpg',
            'twitter:site' => '@mysite',
            'twitter:card' => 'summary_large_image',
        ],
    ],

    //Redirects
    'redirects' => [
        '/path/to/foo' => '/path/to/other/foo',
        '/path/to/bar' => 'http://example.com/path/to/bar'
     ],

    //Sites
    'sites' => [
    '[*]' => JPATH_ROOT.'/sites/default'
    ],

     //Template
     'template'        => 'protostar',
     'template_config' => ['fluidContainer' => 1],

     //Composer path
     'composer_path' => $config->site_path.'/vendor',
);
```

## Caching Options

### Http Caching

#### http_cache
This setting allows you to enable or disable the http cache. By default, the cache is disabled if Joomla debug is enabled. 

#### http_cache_path
This setting defines the path used to store the http cache. The filename is composed as follows `document_[key]` The key is then calculated as follows `crc32($key.PHP_VERSION)`;

#### http_cache_time
This setting allows you to define the `max-age` cache directive. This accepts values in seconds. The default cache time is set to 15 minutes.

> The max-age directive states the maximum amount of time in seconds that fetched responses are allowed to be used again (from the time when a request is made). For instance, “max-age=900” indicates that an asset can be reused (remains in the browser cache) for the next 900 seconds.

#### http_cache_time_proxy

This setting allows you to define the `s-maxage` cache directive. This accepts values in seconds. The default proxy cache time is set to 120 minutes or 2 hours.

> The “s-” stands for shared as in “shared cache”. This directive is explicitly for CDNs among other intermediary caches. This directive overrides the max-age directive and expires header field when present.

See also: [Caching > Http](https://github.com/joomlatools/joomlatools-pages/wiki/Caching#3-http-caching)

### Data Caching

The data cache auto-refreshes itself if a data file is modified, or if the cache has expired.

#### data_cache
This setting allows you to enable or disable the data cache. By default, the cache is disabled if Joomla debug is enabled. 

#### data_cache_time
This setting allows you to define the cache lifetime. This accepts values in seconds. The default cache time is set to 1 day.

#### data_cache_path
This setting defines the path used to store the data cache. The filename is composed as follows `data_[key]` The key is then calculated as follows `crc32($key.PHP_VERSION)`;

See also: [Caching > Object](https://github.com/joomlatools/joomlatools-pages/wiki/Caching#1-object-caching)

### Page Caching

The page cache auto-refreshes itself if a page is modified, or of the cache has expired.

#### page_cache
This setting allows you to enable or disable the page cache. By default, the cache is disabled if Joomla debug is enabled. 

#### page_cache_time
This setting allows you to define the cache lifetime. This accepts values in seconds. The default cache time is set to 1 day.

#### page_cache_path
This setting defines the path used to store the page cache. The filename is composed as follows `page_[key]` The key is then calculated as follows `crc32($key.PHP_VERSION)`

See also: [Caching > Object](https://github.com/joomlatools/joomlatools-pages/wiki/Caching#1-object-caching)

### Remote Caching

The remote cache cannot auto-refresh itself, the cache will only be refreshed if it has expired.

#### remote_cache
This setting allows you to enable or disable the remote cache. By default, the cache is disabled if Joomla debug is enabled. 

#### remote_cache_time
This setting allows you to define the cache lifetime. This accepts values in seconds. The default cache time is set to 1 day.

#### remote_cache_path
This setting defines the path used to store the remote cache. The filename is composed as follows `remote_[key]` The key is then calculated as follows `crc32($key.PHP_VERSION)`;

See also: [Caching > Object](https://github.com/joomlatools/joomlatools-pages/wiki/Caching#1-object-caching)

### Template Caching

The template cache auto-refreshes itself if a template file was modified. It doesn't have a setting to define the cache lifetime.

#### template_cache
This setting allows you to enable or disable the template cache. By default, the cache is disabled if Joomla debug is enabled. 

#### template_cache_path
This option defines the path used to store the template cache. The filename is composed as follows `template_[key]` The key is then calculated as follows `crc32($key.PHP_VERSION)`;

See also: [Caching > Template](https://github.com/joomlatools/joomlatools-pages/wiki/Caching#2-template-caching)

### Using the Joomla cache

To use the Joomla cache manager the different cache paths need to be configured to make use of the Joomla cache location: `JPATH_CACHE`

````php
return array(

    'page_cache_path'     => JPATH_CACHE.'/pages',
    'http_cache_path'     => JPATH_CACHE.'/pages_documents',
    'data_cache_path'     => JPATH_CACHE.'/pages_data',
    'remote_cache_path'   => JPATH_CACHE.'/pages_remote',
    'template_cache_path' => JPATH_CACHE.'/pages_templates',
);
````

## Page Options

### metadata

The `metadata` setting allows you to define default page metadata. You can, for example, use this to set your Opengraph defaults and, if you are using Facebook, insert the Facebook pixel for each page.

```
'metadata' => [
   'og:site_name' => 'My Site',
   'og:image'     => '/images/layout/card.jpg',
   'twitter:site' => '@mysite',
   'twitter:card' => 'summary_large_image',
   'fb:pages'     => '12341245437655'
]
);
```

See also: [Page > Metadata > Opengraph](https://github.com/joomlatools/joomlatools-pages/wiki/OpenGraph) 

## Collection Options

### collections

The `collections` setting allows you to define named collections which you can then access anywhere in your code using the `collection([name])`methods. 

````php
'collections' => [
   'pages' => [
      'state' => ['level' => 1, 'visible' => true]
    ],
    'repositories' => [
       'model' => 'webservice?url=https://api.github.com/path/to/repo',
    ]
],
````

For example, to retrieve the stargazer count for each Github repository you could do

```php
<? foreach(collection('respositories') as $respository): ?>
<?= $repository->stargazers_count ?>
<? endforeach ?>
```

See also: [Page > Collection](https://github.com/joomlatools/joomlatools-pages/wiki/Collection) 

## Routing Options

### redirects

Redirects can be configured using `redirects` setting and uses the format: `array('/path' => '/target')`. The target can be both an internal path, or an external URL.

If the redirect is an internal path it will use a 307 temporary redirect, if the redirect is an external URL it will use a 301 permanent redirect.

````php
'redirects' => 
   '/path/to/foo' => '/path/to/other/foo'             //internal
   '/path/to/bar' => 'http://example.com/path/to/bar' //external
]
````

See also: [URLs and Linking > Redirects](https://github.com/joomlatools/joomlatools-pages/wiki/Redirects) 

### sites

The `sites` setting allows to configure your Pages root directory location `/joomlatools-pages` and add additional sites. It  uses the format: `array('route' => '/directory')`. 

To change the default root directory you can add the following to your configuration: 

````php
'sites' => [
    '[*]' => JPATH_ROOT.'/sites/default'  
]
````

See also: [Advanced > Multisite](https://github.com/joomlatools/joomlatools-pages/wiki/Multisite) 

## Template Options

### template

The `template` setting defines the Joomla template instead of relying on the configured template in Joomla.

````php
'template' => 'protostar'
````

### template_config

The `template_config` setting sets the Joomla template configuration. If no template is defined the config will be applied to the active Joomla template.

````php
'template_config' => ['fluidContainer' => 1];
````
``

##

[Previous: Redirects](https://github.com/joomlatools/joomlatools-pages/wiki/Redirects) | [Next: Caching](https://github.com/joomlatools/joomlatools-pages/wiki/Caching)