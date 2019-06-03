#### Table of contents

- [Routes](#routes)
- [Redirects](#redirects)
- [Canonical Url](#canonical-url)

## Routes

### Defining routes
Routes are defined in the page frontmatter using the `route` property.

*Example:* `route: the-page-route`

*Note:* If the route property is not defined, the default route will be set to the absolute path of the page.

### Route Aliases
Multiple routes can be defined for the same page. The first route is considered as the canonical route and is used to create the canonical URL for the page.
```
route:
- page/route
- my-page-alias
```

*Note:* If multiple routes are defined and you wish to include the absolute page route, you need to manually add it again. If you define it first, it will be the canonical route.

### Dynamic routes
Wildcards let you capture multiple routes at once. Wildcards are available anywhere in your route pattern and there aren’t any limits to how many you can use.

Wildcards need to be placed between `[...]` and can contain a named parameter prefixed by a match type. 

*Example:* `/users/[digit:id]`

Wildcards can be made optional when they are appended with a `?`. 

*Example:* `/users/[digit:id]?`

#### Match Types
You can use the following limits on your named parameters.
```
- *                    // Match all request URIs
- [digit]              // Match a numeric character
- [digit:id]           // Match numeric characters as 'id'
- [alpha:action]       // Match alphanumeric characters as 'action'
- [:action]            // Match anything up to the next / or end of the URI as 'action'
- [create|edit:action] // Match either 'create' or 'edit' as 'action'
- [*]                  // Catch all (lazy, stops at the next trailing slash)
- [*:trailing]         // Catch all as 'trailing' (lazy)
- [**:trailing]        // Catch all (possessive - will match the rest of the URI)
- .[:format]?          // Match an optional parameter 'format' - a / or . before the block is also optional
```
The character before the colon (the 'match type') is a shortcut for one of the following regular expressions:

```
'digit' => '[0-9]++'
'alnum' => '[0-9A-Za-z]++'
'alpha' => '[A-Za-z]++',
'*' => '.+?'
'**' => '.++'
'' => '[^/.]++'
```
*Note:* You can define your own expressions for each resolver using the `types` resolver config option.

## Redirects
The router supplies a redirect resolver to handle permanent redirects. Redirects can be configured using 'redirects' config option and use the format: `array('/path' => '/target')`.

A path and/or target can be dynamic in which case named path arguments will be replaced in the target (if they exist).

*Example:* `array('/oldblog/[digit:year]' => '/newblog/[:year]')`

The target can be a local route, or an external URL.

*Example:* `array('/blog/[digit:year]' => 'http://blog.site.com/[:year]')`

## Canonical URL
A canonical URL is always set in the response headers (even if the canonical route is used). This ensures clean self-referential URL's.

See also: [Using Rel Canonical on All Pages for Duplicate Content Protection](http://www.thesempost.com/using-rel-canonical-on-all-pages-for-duplicate-content-protection/)