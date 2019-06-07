Joomlatools Pages supports 2 methods of redirecting routes. “External” (ie. permanent) redirects, and "Internal" (ie. temporary) redirects. They both have their pros and cons.

## Internal

An internal redirect is a dummy, easy to remember URL that redirects you to a permanent URL. It informs search engines and browsers that the changes is only temporary and might change in the future.

### Use cases 

A perfect use case would be to create a example.com/promo URL that redirects you to example.com/blog/2016/09-this-months-promo. You can change this redirect to any URL, any time, and never have to update your marketing material, ad buy, ad so on.

### Best Practices
Internal routes are temporary 302s and should not be used as permanent redirects, to generate a permanent redirect always use a fully qualified URL. 

## External 

An external redirect is a permanent redirect from one URL to another. It sends the page visitors and search engines to a different URL than the one they originally typed into their browser or selected from a search engine results page. 

These redirects also link various URLs under one umbrella so search engines rank all of the addresses based on the domain authority from inbound links. 

### Use cases

- To rebrand or rename a website with a different URL
- To direct traffic to a website from other URLs owned by the same organization

### Best Practices
Browsers cache 301 redirects aggressively, so use these accordingly. Ideally 301 redirects should be handled via rules in an .htaccess file or nginx conf rule. Server level redirects are faster because the requests don’t have to run Pages to find where to send the request to.

### Configuring





Redirects can be configured using 'redirects' config option and use the format: `array('/path' => '/target')`.

A path and/or target can be dynamic in which case named path arguments will be replaced in the target (if they exist).

*Example:* `array('/oldblog/[digit:year]' => '/newblog/[:year]')`

The target can be a local route, or an external URL.

*Example:* `array('/blog/[digit:year]' => 'http://blog.site.com/[:year]')`