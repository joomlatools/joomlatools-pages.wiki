A collection can easily be retrieved from any database table.

#### Table of contents
- [Frontmatter](#frontmatter)
- [Custom Collections](#custom-collections)
- [Example](#example)

## Frontmatter
A database collection can be simply defined by specifying the table where the collection should be retrieved from, for example:
```yaml
collection:
   model: database?table=users
```
*Note:* `database` is a shortcut for the `com:pages.model.database` identifier

### Query table

The `table` query parameter defines the name of the table and also accepts a table identifier, in the form of com:[component].database.table.[name].

## Custom Collections

To create custom filesystem collections you need to extend the [`ComPagesModelDatabase`](https://github.com/joomlatools/joomlatools-pages/blob/master/code/site/components/com_pages/model/database.php) class.

## Example

[todo]

##

[Previous: Filesystem](https://github.com/joomlatools/joomlatools-pages/wiki/Filesystem-Collection) | [Next: Web Service](https://github.com/joomlatools/joomlatools-pages/wiki/Web-Service-Collection)