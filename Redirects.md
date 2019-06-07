Joomlatools Pages supports 2 methods of redirecting routes. “External” (ie. permanent) redirects, and "Internal" (ie. temporary) redirects. They both have their pros and cons.

## Internal

An internal redirect is a dummy, easy to remember URL that redirects you to a permanent URL. A perfect use case would be to create a example.com/promo URL that redirects you to example.com/blog/2016/09-this-months-promo. You can change this redirect to any URL, any time, and never have to update your marketing material, ad buy, ad so on.

### Configuring



### Best Practices
Vanity routes are temporary/utility 302s and should not be used as permanent redirects. It’s a Google thing.

Redirects can be configured using 'redirects' config option and use the format: `array('/path' => '/target')`.

A path and/or target can be dynamic in which case named path arguments will be replaced in the target (if they exist).

*Example:* `array('/oldblog/[digit:year]' => '/newblog/[:year]')`

The target can be a local route, or an external URL.

*Example:* `array('/blog/[digit:year]' => 'http://blog.site.com/[:year]')`