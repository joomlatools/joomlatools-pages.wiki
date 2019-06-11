Joomlatools Pages comes out-of-the-box with template functions that help you to easily customise your template. Functions are only supported for the PHP engine. Of course, you can also use any PHP function in your templates. 

#### Table of contents
- [page()](#page)
- [collection()](#collection) 
- [data()](#data)
- [route()](#route)
- [state()](#state)
- [attributes()](#attributes)
- [helper()](#helper)
- [date()](#date)
- [slug()](#slug)
- [import()](#import)

## page()

The `page()` template function allows you to retrieve a page object which contains the page [properties](#properties) such as title, content, layout, etc.

You can use the `page()` function to target the current page or any active page. If a page path is not provided, the method will return the current page.

Examples: 
```php
$title = page()->title;                // Return the title of the current page.
$title = page('path/to/page')->title;  // Return the title of another page, not the current page.
```

See also: [[Page]]

## collection()

The `collection()`template function allows you to retrieve a collection. It will return an [traversable](https://www.php.net/manual/en/class.traversable.php) object.

The `$state` function parameter should be a php array that defines the specific state to be used to filter the collection.

See also: [Page > Collection](https://github.com/joomlatools/joomlatools-pages/wiki/Page-Collection)

Example:
```
$collection = collection('pages', ['limit' => 3, 'order' => 'shuffle');
```

## data()

The `data($path)` template function allows to work with structured data in templates. It receives a relative path or URL to the data file that needs to be loaded.

Example:
```
$data = data('company/team');
```

See also: [[Data]]

## route() 

If you want to generate a url for a page you can use the `route($page, $query = array(), $escape = false)`template function. The functions accepts three parameters:

- `$page`: A page path, or page object 
- `$query`: Additional query parameters used to generate the url
- `$escape`: If true, the url will be escaped, for example for use in javascript.

Fragments that are included in the path are also appended to the resulting url.

Example:

```
$url = route('path/to/page#fragment');
```

or 

```
$url = route(page()#fragment);
```


See also: [URL's and Linking > Routing](https://github.com/joomlatools/joomlatools-pages/wiki/Routing)

## state() 

The `state()` function gives you access to the active state. It returns a [`KModelStateInterface`](https://github.com/joomlatools/joomlatools-framework/blob/master/code/libraries/joomlatools/library/model/state/interface.php) object.

Example:
```
$state = state();
```

See also: [Collection > State](https://github.com/joomlatools/joomlatools-pages/wiki/Collection#state)

## attributes()

The `attributes()` template function allows you to generate HTML element attributes. This is especially useful if the attribute could be empty and you don't want to render its name. For example:
```html
<a <?= attribute('class', $classes);?> <!-- if $classes is empty, it will not generate anything.-->
```

## helper()

The `helper($identifier, $config = array())` template function allows to include template helpers, it accept a helper identifier and an optional array of config options for the helper. 

See also: [Templates > Helpers](https://github.com/joomlatools/joomlatools-pages/wiki/Helpers)

## date()

[todo]

## slug()

[todo]