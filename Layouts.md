Layouts are templates that wrap around your content. They allow you to have the source code for your template in one place so you don’t have to repeat things like your navigation and footer on every page.

#### Table of Contents
* [Frontmatter](#fontmatter)
* [Loading Layouts](#loading-layouts)
* [File Naming](#file-naming)

## Frontmatter

A layout can either be a string value or an array. If it is a string, it is the relative path to the layout. In case of an array, an additional `path` property defines the layout path, the other properties are overrides for layout variables.

If a layout is defined in the page front matter of a page, it is loaded from the `/layouts` folder. If no layout is defined, the default layout that is part of the component is loaded.

## Loading layouts

The layout is a relative path and can include subfolders. 

Example:
```yaml
layout: file
layout: folder/file
```
The layout follows the same naming conventions as the page, and is auto-discovered. The specific template engine is loaded based on the filename suffix.

## File Naming

The file extension should be the layout format, suffixed with the template engine used to render the layout.

* `mypage.html.php` (php engine)
* `mypage.html.md` (markdown engine)

## Properties
A layout can also have a frontmatter. The frontmatter becomes available as PHP variables in the layout.

## Layout inheritance
When a layout specifies another layout, it means the content of the first layout will be injected into the `ktml:content` tag of the second layout. As an analogy, think of [Russian dolls](https://en.wikipedia.org/wiki/Matryoshka_doll) that fit into each other. Each layout fits into another layout that it specifies. See: [How layouts work](https://jekyllrb.com/tutorials/convert-site-to-jekyll/#how-layouts-work).

At the same time, the frontmatter of the layouts will be merged. If an inner layout specifies the same variable as an outer layout, the outer layout will receive the value defined in the inner layout. This allows to use the frontmatter to dynamically adjust the behavior of the outer layout.

## Page Objects in Layouts
In each layout, you can get the page object and its properties using the `page()` method. This example shows how you can change a layout property:
```
<? page()->layout->country = “Geneva” ?>
```
You can also make use of the `page()` and `collection()` functions.

Examples:
```
collection('pages , ['path' => '.', 'recursive' => true, 'limit' => 1])
var_dump(page(‘.’));
page(‘about’)->title
```

You can also add the page content to the layout using `$page->content`. The result will be the same as using `<ktml:content>`, which gets the currently rendered content from the template object.

**Note:** `<ktml:content>` gets the currently rendered content from the template object. It allows the current layout to decorate that content, and replace it back into the template object.
