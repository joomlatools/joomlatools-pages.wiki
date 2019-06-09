A collection can easily be retrieved from any URL.

#### Table of contents
- [Frontmatter](#frontmatter)
- [Custom Collections](#custom-collections)

## Frontmatter
A web service collection can be simply defined by specifying the URL where the collection should be retrieved from, for example:
```yaml
collection:
   source: webservice?url=http://www.example.com
```
*Note:* `webservice` is a shortcut for `com:pages.model.webservice`.

The `url` parameter defines the location for the web service collection and can be templated using the template URI's standard. When a template URI is used, the model state will be used to expand the template URL, for example:
```yaml
collection:
   source: webservice?url=http://example.com{+path}{/segments*}{?query,data*}
   state:
     path: /foo/bar
     segments: ['one', 'two']
     query:  test
     data: 
        more: value
```
The resulting URL would be `http://example.com/foo/bar/one/two?query=test&more=value`.

For more info on using template URIs for webservice collections, please see: joomlatools/joomlatools-framework#262.

## Custom Collections
To create custom webservice collections you need to extend the [`ComPagesModelWebservice` class](https://github.com/joomlatools/joomlatools-pages/blob/master/code/site/components/com_pages/model/webservice.php).