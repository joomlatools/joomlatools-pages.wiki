A collection is a group of pages. If you want to create a blog, a page collection is just what you need. A collection allows you to render a list of pages while supporting pagination, ordering, sorting and recursing through a pages folder structure. 

## Definition
A collection is defined in the frontmatter of the page.
```yaml
collection: 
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
### Layout
The layout allows you to specify the layout that should be used for each of the pages returned. The layout is only used if the page doesn't have it's own layout defined.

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
### Ordering
Data can be ordered per folder by adding a .order.[format] file to the folder that specifies the specific ordering of all the data files, both files and directories can be ordered. Type can be any data format: YAML, JSON, INI, PHP, and XML.

Example with YAML:
```
- file1.md
- fileB.md
- folderA
- folderB
```
By default, a page collection is sorted by order, unless specified otherwise in the sort collection state.

### Templates
A collection has two core templates:

* `com:pages.pages.newsfeed.rss` to render newsfeeds
* `com:pages.pages.sitemap.xml` to render a sitemap

To define a template for a specific format, just add it to the page. 
Example: `/blog/index.rss.php` for a page that returns rss, call it in the url as http://mysite.com/blog.rss

## Example
The following example will render a list of the titles of the different posts. The files are fetched from the same folder as the page.
```
<ul>
<? foreach(pages() as $page): ?>
    <li><?= $page->title ?></li>
<? endforeach ?>
</ul>
```