Redirects can be configured using 'redirects' config option and use the format: `array('/path' => '/target')`.

A path and/or target can be dynamic in which case named path arguments will be replaced in the target (if they exist).

*Example:* `array('/oldblog/[digit:year]' => '/newblog/[:year]')`

The target can be a local route, or an external URL.

*Example:* `array('/blog/[digit:year]' => 'http://blog.site.com/[:year]')`

## Canonical URL
A canonical URL is always set in the response headers (even if the canonical route is used). This ensures clean self-referential URL's.

See also: [Using Rel Canonical on All Pages for Duplicate Content Protection](http://www.thesempost.com/using-rel-canonical-on-all-pages-for-duplicate-content-protection/)