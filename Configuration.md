<?php
return array(
    //Http Caching
    'http_cache'            => JDEBUG ? false : true,
    'http_cache_path'       => JPATH_ROOT.'/joomlatools-pages/cache',
    'http_cache_time'       => 900, // 15 minutes
    'http_cache_time_proxy' => 60*60*24, // 1 day 

    //Page caching
    'page_cache'            => JDEBUG ? false : true,
    'page_cache_time'       => 60*60*24, // 1 day
    'page_cache_path'       => JPATH_ROOT.'/joomlatools-pages/cache',

    //Data caching
    'data_cache'            => JDEBUG ? false : true,
    'data_cache_time'       => 60*60*24, // 1 day
    'data_cache_path'       => JPATH_ROOT.'/joomlatools-pages/cache',

    //Remote caching
    'remote_cache'          => JDEBUG ? false : true,
    'remote_cache_time'     => 60*60*24, // 1 day
    'remote_cache_path'     => JPATH_ROOT.'/joomlatools-pages/cache',

    //Template caching
    'template_cache'        => JDEBUG ? false : true,
    'template_cache_path'   => JPATH_ADMINISTRATOR.'/cache/koowa.templates',

    //Named Collections
    'collections' => [
        'pages' => [
            'state' => ['level' => 1, 'visible' => true]
        ],
        'repositories' => [
            'source' => 'webservice?url=https://api.github.com/path/to/repo',
        ]
    ],

    //Page metadata
    'metadata' => [
        'og:site_name' => 'My Site',
        'og:image'     => '/images/layout/card.jpg',
        'twitter:site' => '@mysite',
        'twitter:card' => 'summary_large_image',
        'fb:pages'     => '12341245437655'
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
     'template_config' => ['fluidContainer' => 1]
);