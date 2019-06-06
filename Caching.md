Caching for Pages is critical to make it run fast. Without caching enabled Pages might feel slow and sluggish, especially if there is a lot going on to render a single page.

PHP caching is critical. You should run a PHP opcache and usercache in order to get the best performance out of Pages. Pages requires PHP7 and makes full use of the build-in Opcode cache.

A key consideration in the design of Pages has been to implement different caching techniques on different levels. There are 3 types of caching happening in Pages. 

## 1. Object caching

Pages will transform page frontmatter, structured data files and remote collections into PHP arrays and cache them on the file system and in the opcode cache. Making them blazing fast.

### Page caching

### Data caching

### Remote caching

## 2. Template caching

Pages will parse all templates and cache them as PHP files. This means that they next time they are loaded they don't need to be parsed again. By caching pages as PHP pages also makes use of the build-in PHP opcode cache.  

## 3. Http caching

Pages support http caching using weak Etag based cache validation. Depending on the cache setting pages can be cached on the server, in a proxy (CDN) or in the browser.

### Cache key
The cache key is based on the URL, user and format, by not using the contents of the page Pages can return the response from cache for subsequent requests for the same resource. The longer the `http_cache_time`, the longer the page will remain valid in our cache.

### Invalidation
Pages uses passive cache cleanup mechanism. Files are stored on disk for a maximum of 1 week. After which, they are garbage collected. This ensure that local cache is cleared for URL's that are not requested, or no longer exists.

### Configuration
Configuration is provided at two levels:

#### 1. Global
The cache can be globally configured by adding a `config.php` file to the `/joomlatools-pages` root folder with the following config options:
```
<?php
  return array(
     'http_cache'             => true,
     'http_cache_time'        => 60*15, (15min)   //browser cache time
     'http_cache_time_proxy'  => 86400*7,(1 week) //proxy cache time
);
```

The `http_cache_time` defines the time a page can be cached by a proxy server (CDN) or by a browser. In case you want to use a longer cache time for the proxy server you can specify this using the `http_cache_time_proxy`. If the `http_cache_time_proxy` < `http_cache_time` it will not be used.

If you set the `http_cache_time` to 0 the page will still be cached but it will be re-validated on each request. Only if the page has changed it will be send back. This is slightly faster, but still requires Pages to re-render the page. 

#### 2. Page Frontmatter
The http cache can be disabled per page and the cache time can also be set. The frontmatter property is:
```
process:
     cache: [true, false,  time]
```
The time is specified in seconds.