Note: If you are not familiar with HTTP Caching, it's best to read up on [joomlatools/joomlatools-framework#36](joomlatools/joomlatools-framework#36).

## Browser Caching
See: [joomlatools/joomlatools-framework#183](https://github.com/joomlatools/joomlatools-framework/pull/183).

## Server caching
Implemented a server side caching mechanism through the built-in Joomla caching adapters.

### Cache key
The server side cache key is based on the URL, user and format, by not using the contents of the page we can return the response from cache for subsequent requests for the same resource. The longer our max-age, the longer the resource will remain valid in our server cache.

### Invalidation
Using a passive cache cleanup mechanism. Files are stored on disk for a maximum of 1 week. After which, they are garbage collected. This ensure that local cache is cleared for URL's that are not requested, or no longer exists.

## Configuration
Configuration is provided at two levels:

### 1. Global
The cache can be globally configured by adding a `docman.php` file to the `/joomlatools-pages` root folder with the following config options:
```
<?php
  return array(
     'cache'         => true,
     'cache_time'    => 7200, //(seconds)
     'cache_private' => false,
);
```
### 2. Frontmatter
The cache can be disabled per page and the cache time can also be set. The frontmatter property is:
```
process:
     cache: [true, false,  time]
```
The time is specified in seconds.