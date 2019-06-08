Collections are simply a group of items. While each Item tends to be unique, Items all share the same data structure. Collections are very powerful and they can be retrieved from different sources: pages, filesystem, database, or webservice.

#### Table of Contents
* [Frontmatter](#fontmatter)
* [Filtering](*filtering)
    * [Sorting](#sorting)
    * [Paginating](#paginating)
    * [Searching](#searching)
* [The collection() function](#the-collection-function)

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
1. [Pages](https://github.com/joomlatools/joomlatools-pages/wiki/Pages-Collection) (default) - a collection will be retrieved from within the pages folder. If a source is not specified in the frontmatter, the collection is automatically `pages`.
2. [Filesystem](https://github.com/joomlatools/joomlatools-pages/wiki/Filesystem-Collection) - a collection will be created from one or more data files in the filesystem. See also: [Data](https://github.com/joomlatools/joomlatools-pages/wiki/Data)
3. [Database](https://github.com/joomlatools/joomlatools-pages/wiki/Database-Collection) - a collection will be created from any database table.
4. [Web Service](https://github.com/joomlatools/joomlatools-pages/wiki/Web-Service-Collection) - a collection will be created from any URL as long as the URL returns structured data.

## Filtering 

The following state properties are available for each collection source, some collection sources define additional state properties that you can use to filter the collection.

* **limit**: the pagination limit
* **offset**: the pagination offset
* **sort**: the sorting of the pages, receives the page property to sort on.
* **order**: the order of pages [asc|desc|shuffle]
* **search**: search the collection for an item(s) with a specific value

### Sorting

A collection can be ordered using the `sort` and `order` states.  You can use any [page property](https://github.com/joomlatools/joomlatools-pages/wiki/Page#frontmatter) to sort on including custom properties.

Example:
```
collection('pages', ['sort' => 'title' , 'order' => 'desc']);
```

It's also possible to retrieve the collection in random order by setting the order to `shuffle`.

### Paginating

A collection can be paginated using the `limit' and `offset` states. Offset defines the item to start from and limit the max amount of items to retrieve from the collection. By default limit will be set to the `List limit` that you have configured in the [Joomla global configuration](https://docs.joomla.org/Help39:Site_Global_Configuration).

Example:
```
collection('pages', ['offset' => 10 , 'limit' => 10]);
```

See also: [Templates > Helpers > Pagination](https://github.com/joomlatools/joomlatools-pages/wiki/Helpers#pagination)

### Searching

A collection can be searched using the 'search' state. The state value needs should be formatted as follows: `[column]:[value]` You can use [any page property](https://github.com/joomlatools/joomlatools-pages/wiki/Page#frontmatter) to search on including custom properties.

Example:
```
collection('pages', ['search' => 'published:1']);
```

## The collection() function

If you want to retrieve a collection can use the `collection($source, $state)` function and it will return a [traversable](https://www.php.net/manual/en/class.traversable.php) object.

The `$state` function parameter should be a php array that defines the specific state to be used to filter the collection.

Example:
```
collection('pages', ['limit' => 3, 'order' => 'shuffle');
```

You can use the `collection()` function without any arguments to retrieve the active collection defined through the active page frontmatter, from any template or layout.

See also: [Templates > Functions](https://github.com/joomlatools/joomlatools-pages/wiki/Functions)