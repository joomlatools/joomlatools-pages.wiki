A collection can easily be retrieved from any URL.

## Defining web service collections
A web service collection can be defined easily by specifying the URL where the collection should be retrieved from. For example:
```yaml
collection:
   source: webservice?url=http://www.example.com
```
*Note:* `webservice` is a shortcut for `com:pages.model.webservice`.

The `url` parameter defines the location for the web service collection, and can be templated using the template URI's standard. When a template URI is used, the model state will be used to expand the template URL. For example:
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
The resulting URL would become `http://example.com/foo/bar/one/two?query=test&more=value`.

For more info on using template URI's for web wervice collections, please see: joomlatools/joomlatools-framework#262.

## Custom web service collections
The ability to create custom collections is provided through extending the `ComPagesModelWebservice` class. See: https://github.com/joomlatools/joomlatools-pages/blob/44fd7e712ec4360617f08ced57f7dfefc3c0d710/code/site/components/com_pages/model/remote.php