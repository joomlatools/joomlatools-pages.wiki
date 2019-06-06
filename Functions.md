Pages comes out of the box with template functions that help you to easily customize your template.

## collection()

The `collection()`template function allows you to retrieve a collection. It will return an [traversable](https://www.php.net/manual/en/class.traversable.php) object.

The `$state` function parameter should be a php array that defines the specific state to be used to filter the collection.

See also: [Page > Collection](https://github.com/joomlatools/joomlatools-pages/wiki/Page-Collection)

Example:
```
collection('pages', ['limit' => 3, 'order' => 'shuffle');

## attributes()
The `attributes()` template function allows you to generate HTML element attributes. This is especially useful if the attribute can be empty and you don't want to render its name. For example:
```html
<a <?= attribute('class', $classes);?> <!-- if $classes is empty, it will not generate anything.-->
```