A route resolver follows a similar mechanism to a response transports. A resolver receives the router object which gives it access to the response and request, and allows it to resolve the request and modify the request and response accordingly.

A resolver has two key methods:

1. `resolve(DispatcherRouterInterface $router)` to resolve the request
2. `generate($path, array $query)` to generate a new route based on a path and optional query info.

The router implements a prioritized queue, where resolvers are called in FIFO order or based on their priority. If the resolver returns `TRUE`, the resolver queue will be halted and the result returned by the router.

The router will always return a fully qualified route as a **HttpUrl** object. It's up the implementing code to render the route or just cast it to string.

## Defining routes
Routes are defined in the page frontmatter using the `route` property.

*Example:* `route: the-page-route`

*Note:* If the route property is not defined, the default route will be set to the absolute path of the page.

## Route Aliases
Multiple routes can be defined for the same page. The first route is considered as the canonical route and is used to create the canonical URL for the page.
```
route:
- page/route
- my-page-alias
```

*Note:* If multiple routes are defined and you wish to include the absolute page route, you need to manually add it again. If you define it first, it will be the canonical route.

## Dynamic routes
Wildcards let you capture multiple routes at once. Wildcards are available anywhere in your route pattern and there aren’t any limits to how many you can use.

Wildcards need to be placed between `[...]` and can contain a named parameter prefixed by a match type. 

*Example:* `/users/[digit:id]`

Wildcards can be made optional when they are appended with a `?`. 

*Example:* `/users/[digit:id]?`

### Match Types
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

## External Redirects
The router supplies a redirect resolver to handle permanent redirects. Redirects can be configured using the new 'redirects' config option and use the format: `array('/path' => '/target')`.

A path and/or target can be dynamic in which case named path arguments will be replaced in the target (if they exist).

*Example:* `array('/oldblog/[digit:year]' => '/newblog/[:year]')`

The target can be a local route, or an external URL.

*Example:* `array('/blog/[digit:year]' => 'http://blog.site.com/[:year]')`

## Routing to a fragment
You can route to a fragment or a specific section of a page. Simply add the `#id-name` to the end of your route.

*Example*: `route([page]#my-fragment)` will result to `http://mysite.com/[page]#my-fragment.`

# Canonical URL
A canonical URL is always set in the response headers (even if the canonical route is used). This ensures clean self-referential URL's.

See also: [Using Rel Canonical on All Pages for Duplicate Content Protection](http://www.thesempost.com/using-rel-canonical-on-all-pages-for-duplicate-content-protection/)

