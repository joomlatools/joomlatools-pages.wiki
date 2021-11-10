Joomlatools Pages comes out-of-the-box with template functions that help you to easily customise your template. Functions are only supported for the PHP engine. Of course, you can also use any PHP function in your templates. 

#### Table of contents
- [page()](#page)
- [collection()](#collection) 
- [data()](#data)
- [route()](#route)
- [snippet()](#snippet)
- [state()](#state)
- [attributes()](#attributes)
- [helper()](#helper)
- [import()](#import)
- [date()](#date)
- [slug()](#slug)
- [json()](#json)
- [format()](#format)
- [replace()](#replace)
- [url()](#url)
- [Custom Functions](#custom-functions)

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

The `collection()`template function allows you to retrieve a collection. It will return a [traversable](https://www.php.net/manual/en/class.traversable.php) object.

The `$state` function parameter should be a php array that defines the specific state to be used to filter the collection.

See also: [Page > Collection](https://github.com/joomlatools/joomlatools-pages/wiki/Page-Collection)

Example:
```
$collection = collection('pages', ['limit' => 3, 'order' => 'shuffle');
```

## data()

The `data($path)` template function allows you to work with structured data in templates. It receives a relative path or URL to the data file that needs to be loaded.

Example:
```
$data = data('company/team');
```

See also: [[Data]]

## route() 

If you want to generate an URL for a page you can use the `route($page, $query = array(), $escape = false)` template function. The function accepts three parameters:

- `$page`: A page path, or page object 
- `$query`: Additional query parameters used to generate the URL
- `$escape`: If true, the URL will be escaped, for example for use in javascript.

Fragments that are included in the path are also appended to the resulting URL.

Example:

```
$url = route('path/to/page#fragment');
```

or 

```
$url = route(page()#fragment);
```


See also: [URLs and Linking > Routing](https://github.com/joomlatools/joomlatools-pages/wiki/Routing)

## snippet()

The snippet() function calls the [snippet template helper](https://github.com/joomlatools/joomlatools-pages/pull/147). The function makes it very easy to define, expand and check if a snippet exists.

**define**

```
<? $snippet = '
<a class="button" href="$url" $attributes>
    $icon<span>$label</span>
</a>'
?>

<? snippet('button', $snippet); ?>
```

**expand**

```
<? snippet('button', [
    'url' => 'http://exampme.com'
    'icon' => /path/to/icon
    'label' => 'Press here'
    'attributes' => attributes([…])
]); ?>
```

**exists**

```
<? if(snippet('button')) : ?>
…
<?endif?>
```

## state() 

The `state()` function gives you access to the active state. It returns a [`KModelStateInterface`](https://github.com/joomlatools/joomlatools-framework/blob/master/code/libraries/joomlatools/library/model/state/interface.php) object.

Example:
```
$state = state();
```

See also: [Collection > State](https://github.com/joomlatools/joomlatools-pages/wiki/Collection#state)

## attributes()

The `attributes()` template function allows you to generate HTML element attributes. This is especially useful if the attribute could be empty and you don't want to render its name. The function can be used in two ways:

#### attributes($key, $value)

For example:
```html
<a <?= attribute('class', $classes);?> <!-- if $classes is empty, it will not generate anything.-->
```

#### attributes($array)

For example:
```html
<a <?= attribute(['class' => $classes, 'id' => 'id']);?> <!-- if $classes is empty, it will not generate a class attribute.-->
```

## helper()

The `helper($identifier, $config = array())` template function allows you to include template helpers, it accepts a helper identifier and an optional array of config options for the helper. 

See also: [Templates > Helpers](https://github.com/joomlatools/joomlatools-pages/wiki/Helpers)

## import()

The `import($path, $data = array())` template function allows you to import a partial into a page or into another partial. For the sake of consistency, it is best to place them in the `/partials` directory.

#### Locating partials

However, you can import partials relative to the root pages folder `/pages`. The path to resolve the location of the partial can be both relative to the folder the partial is imported in, or absolute to the root pages folder.

The following partials are resolved against the root pages folder:

* `file.html`
* `folder/file.html`

The following partials are resolved relative to the folder the partials are imported into.

* `../file.html`
* `../folder/file.html`

#### Passing variables 

You can also pass variables to a partial. For example, suppose you have a partial called `note.html` in your `/partials` directory that contains this formatting:

````php
<div>
<?= $note ?>
</div>
````

The `<?= $note ?>` is a variable that gets populated when you import the partial and specify a value for that parameter, like this:

````php
<?= import('/partials/note.html, ['content' => "This is my sample note."]) ?>
````

The value of content (which is "This is my sample note") will be inserted into the `$note` variable.

Passing variables to includes is especially helpful when you want to hide away complex formatting from your Markdown content.

See also: [Templates > Partials](https://github.com/joomlatools/joomlatools-pages/wiki/Partials)

## date()

[todo]

## slug()

[todo]

## json()

[todo]

## format()

[todo]

## replace()

[todo]

## debug()

[todo]

## url()

[todo]

## user()
The `user([username|id])` template function allow to load a user object for a specific user.

* The function accepts a user `id`, or `username` as parameter and will return the respective user object if the user exists, or an anonymous object if no user can be found
* If no parameter is passed it will return the active user object or an anonymous object if no user is logged in


## Custom functions

You can also define your own custom template functions. Template functions can be defined in two places:

1. A custom extension: `/extensions/[name]/template/function/[file].php`
2. The `pages` extension (*): `/extensions/pages/template/function/[file].php`

The pages extension is a special reserved namespace that cannot be used. 

The `[file]` name represents the function name and the file should return an [closure](https://www.php.net/manual/en/functions.anonymous.php). Using `$this` inside the closure will return the active template object ([ComPagesTemplateDefault](https://github.com/joomlatools/joomlatools-pages/blob/master/code/site/components/com_pages/template/default.php)).

For example `/extensions/[name]/template/function/foo.php`

````php
<?php
return function($var)
{
    return $var;
};
````

Can be called as `<?= foo('bar') ?>`.

### Overwriting existing functions

Please take note that if a custom function uses the same name as a build in php function or a build in Pages function it will overwrite that function. This is a very powerful mechanism as it allow you to extend PHP as a programming language. However to prevent possible conflicts it's recommended to prefix your own custom functions.

