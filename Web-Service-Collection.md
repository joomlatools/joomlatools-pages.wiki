A collection can now easily be retrieved from any URL.

1. Defining web service collections
A remote collection can be defined easily by specifying the url where the collection should be retrieved from. For example:

collection:
   source: webservice?url=http://www.example.com
webserviceis a shortcut for com:pages.model.webservice

The urlparameter defines the location for the remote collection and can be templated using the template URI's standard. When a template uri is used the model state will be used to expand the template url. For example:

collection:
   source: webservice?url=http://example.com{+path}{/segments*}{?query,data*}
   state:
     path: /foo/bar
     segments: ['one', 'two']
     query:  test
     data: 
        more: value
The resulting URL would become http://example.com/foo/bar/one/two?query=test&more=value.

For more info see on using template uri's for remote collections please see: joomlatools/joomlatools-framework#262

2. Custom remote collections
The ability to create custom collections is provided through extending the ComPagesModelWebservice class. See: https://github.com/joomlatools/joomlatools-pages/blob/44fd7e712ec4360617f08ced57f7dfefc3c0d710/code/site/components/com_pages/model/remote.php

Remote data cache
The data client cache stores a file per url prefixed with 'remote_'. The file contains the data as a php array.

A ComPagesDataClient::cache_time config option to allow defining the cache expiration time in seconds, default 60*60*24 or 1 day.

A ComPagesDataClient::cache_path config option to allow the cach location, defaults to /joomlatools-pages/cache

Remote data cache configuration
Added following config options:

remote_cache: JDEBUG ? false : true
remote_cache_time: 60*60*24, //1d
remote_cache_path: /joomlatools-pages/cache

Notes
The ComPagesModelAbstract has been renamed to ComPagesModelCollection. To implement base custom collections you need to specialise this class.

The creation of a collection and a page entity has been moved from ComPagesModelPage to ComPagesModelFactory