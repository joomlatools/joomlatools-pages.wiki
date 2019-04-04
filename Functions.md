Pages comes out of the box with template functions that help you to easily customize your template.

## attributes()
The `attributes()` template function allows you to generate HTML element attributes. This is especially useful if the attribute can be empty and you don't want to render its name. For example:
```html
<a <?= attribute('class', $classes);?> <!-- if $classes is empty, it will not generate anything.-->
```