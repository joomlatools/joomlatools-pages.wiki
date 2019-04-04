**Table of Contents**
* [Definition](#definition)
* [Ordering](#ordering)
* [Templates](#templates)
* [Methods](#methods)
* [Example](#example-2)

A collection is a group of pages. If you want to create a blog, a page collection is just what you need. A collection allows you to render a list of pages while supporting pagination, ordering, sorting and recursing through a pages folder structure. 

## Definition
A collection is defined in the frontmatter of the page.
```yaml
collection: 
   source: string
   state:
        limit: int 
        offset: int
        order: desc/descending/asc/ascending/shuffle
        sort: string
        category: string
        sitemap: bool
        path: url
        recurse: bool
        level: int
        visible: true
    page:
         layout: string
```

### Source
A collection can be created from different source types which could be model or controller identifiers:
1. [Pages](https://github.com/joomlatools/joomlatools-pages/wiki/Pages-Collection) - a collection will be retrieved from within the pages folder.
2. [Filesystem](https://github.com/joomlatools/joomlatools-pages/wiki/Filesystem-Collection) - a collection will be retrieved from anywhere in the filesystem.
3. [Database](https://github.com/joomlatools/joomlatools-pages/wiki/Database-Collection) - a collection will be retrieved form any database table.
4. [Web Service](https://github.com/joomlatools/joomlatools-pages/wiki/Web-Service-Collection) - a collection will be retrieved form any URL.

If the source is not specified in the frontmatter, the collection source is automatically `pages`.

### State

* **limit**: the pagination limit
* **offset**: the pagination offset
* **order**: the ordering of pages
* **sort**: the sorting of the pages, receives a data column name. To sort by date, use 'date'.
* **category**: return pages from a specific category only. By default, the category is the name of the folder the pages are nested in.
* **sitemap**: if true, the page will only return pages that have sitemap set to 'true'. This is used to create a sitemap.
* **path**: the base path to use for the collection, default is the path where the collection is defined in.
* **visible**: Indicates if the page should appear in the navigation or not
* **recurse**: Recurse child folders, default 1
* **level**: Maximum level to recurse, default 0

### Page
The page option sets the default global properties for all the pages in the collection. For example, it sets the default layout or visibility state for all pages in the collection.

### Layout
The layout allows you to specify the layout that should be used for each of the pages returned. The layout is only used if the page doesn't have it's own layout defined.

## Ordering
By default, files and folders are sorted alphabetically. But if you want to set a custom order for your files and folders, all you need is a `.order.[format]` file. Inside this file, you can specify the order of all the data files of a folder.

### Example
Let's say you have pages `home.html.php`, `about.html.md`, and `contact.html.md`. Without the `.order` file, the pages will be ordered alphabetically as:
```
* about.html.md
* contact.html.md
* home.html.php
``` 

But if we want the home page to go first, we could create a file called `.order.yaml` which contains the following:
```
- home.html.php
- about.html.md
- contact.html.md
```

### Notes
* The file types you can use for the order file are **YAML**, **JSON**, **INI**, **PHP**, and **XML**.
* The page ordering is also not limited to files. You can order both files and folders.

#### Example:
```
- fileA.html.md
- fileB.html.md
- folder1
- folder2
```

## Templates
A collection has two core templates:

* `com:pages.pages.newsfeed.rss` to render newsfeeds
* `com:pages.pages.sitemap.xml` to render a sitemap

To define a template for a specific format, just add it to the page. 
Example: `/blog/index.rss.php` for a page that returns rss, call it in the url as http://mysite.com/blog.rss

## Methods

The `pages($path, $state)` method can be used to access the collection and will return an iterator or an iteratable object.
The `$state` method parameters can be a php array, or a use a shorthand syntax of 'option:value, option:value'. 
Example:
```
pages('blog', 'limit:3, order:shuffle');
```

Note: it's possible to only retrieve the folders and not the pages by calling `getFolders()` on the returned entity. Example: 
```
pages('blog', 'recurse: true')->getFolders()
```

The `page($path)` method can be used to access a specific page and will return the page object.

## Example
The following example will render a list of the titles of the different posts. The files are fetched from the same folder as the page.
```
<ul>
<? foreach(pages() as $page): ?>
    <li><?= $page->title ?></li>
<? endforeach ?>
</ul>
```
