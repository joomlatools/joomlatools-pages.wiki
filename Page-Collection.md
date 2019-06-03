**Table of Contents**
* [Frontmatter](#fontmatter)
* [Filtering](*filtering)
    * [Ordering](#ordering)
    * [Paginating](#paginating)
    * [Sorting](#sorting)
    * [Searching](#searching)
* [Template Functions](#template-functions)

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

## Filtering 

Following state properties are available for each collection source, some collection sources define additional state properties you can use to filter the collection.

* **limit**: the pagination limit
* **offset**: the pagination offset
* **sort**: the sorting of the pages, receives page property to sort on.
* **order**: the order of pages, asc, desc
* **search**: search the collection for a items with a specific value

### Ordering

### Paginating

### Sorting

### Searching

## Template Functions

If you are using the php engine and you want to get information about a page you can use the `collection($source, $state)` function to access the collection and  return an iterator or an iteratable object.

The `$state` function parameter should be a php array that defines the specific state to be used to filter the collection.

Example:
```
collection('pages', ['path' => 'blog', limit' => 3, 'order' => 'shuffle');
```
