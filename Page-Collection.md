**Table of Contents**
* [Frontmatter](#fontmatter)
* [Ordering](#ordering)
* [Templates](#templates)
* [Methods](#methods)
* [Example](#example-2)

A collection is list of data items which is retrieved from a specific source: pages, filesystem, database, or webservice.

## Frontmatter
A collection is defined in the frontmatter of the page.
```yaml
collection: 
   source: string
   state:
        limit: int 
        offset: int
        order: desc/descending/asc/ascending/shuffle, asc
        sort: string, order
```

### Source
A collection can be retrieved from various sources:
1. Pages (default) - a collection will be retrieved from within the pages folder. If a source is not specified in the frontmatter, the collection is automatically `pages`.
2. [Filesystem](https://github.com/joomlatools/joomlatools-pages/wiki/Filesystem-Collection) - a collection will be created from one or more data files in the filesystem. See also: [Data](https://github.com/joomlatools/joomlatools-pages/wiki/Data)
3. [Database](https://github.com/joomlatools/joomlatools-pages/wiki/Database-Collection) - a collection will be created form any database table.
4. [Web Service](https://github.com/joomlatools/joomlatools-pages/wiki/Web-Service-Collection) - a collection will be created form any URL as long as the URL return structured data.

### State

* **limit**: the pagination limit
* **offset**: the pagination offset
* **order**: the ordering of pages
* **sort**: the sorting of the pages, receives a data column name. To sort by date, use 'date'.
* **search**: search the collection for a specific value

## Templates
A collection has two core templates:

* `com:pages.collection.newsfeed.rss` to render an RSS feed
* `com:pages.collection.sitemap.xml` to render a sitemap

To define a template for a specific format, just add it to the page. 
Example: `/blog/index.rss.php` for a page that returns rss, call it in the url as http://mysite.com/blog.rss

## Methods

The `collection($source, $state)` method can be used to access the collection and will return an iterator or an iteratable object.
The `$state` method parameters can be a php array, or a use a shorthand syntax of 'option:value, option:value'. 
Example:
```
collection('pages', ['path' => 'blog', limit' => 3, 'order' => 'shuffle');
```
