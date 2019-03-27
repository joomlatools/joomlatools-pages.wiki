## Route resolving
A route resolver follows a similar mechanism to a response transports. A resolver receives the router object which gives it access to the response and request and allow it to resolve the request and modify the request and response accordingly.

A resolver has two key methods:

1. `resolve(DispatcherRouterInterface $router)`: to resolve the request
2. `generate($path, array $query)`: to generate a new route based on a path and optional query info.

The router implements a prioritized queue, then resolvers are called in FIFO order or based on their priority. If the resolver returns `TRUE`, the resolver queue will be halted and the result returned by the router.

The router will always return a fully qualified route as a **HttpUrl** object. It's up the implementing code to render the route or just cast it to string.

### 1. Defining routes
Routes are defined in the page frontmatter using the `route` property.

*Example:* 
```
route: the-page-route
```

*Note:* If the route property is not defined, the default route will be set to the absolute path of the page.

### 2. Route Aliases
Multiple routes can be defined for the same page. The first route is considered as the canonical route and is used to create the canonical url for the page.
```
route:
- page/route
- my-page-alias
```

*Note:* If multiple routes are defined and you wish to include the absolute page route, you need to manually add it again. If you define it first, it will be the canonical route.

### 3. Dynamic routes
Wildcards let you capture multiple routes at once. Wildcards are available anywhere in your route pattern and there aren’t any limits to how many you can use.

Wildcards need to be placed between `[...]` and can contain a named parameter prefixed by a match type.

*Example:* `/users/[digit:id]`


Wildcards can be made optional when they are appended with a `?`.

*Example:* `/users/[digit:id]?`

