The filesystem collection allows you to easily retrieve data from any path in the filesystem. The files should contain structured data. The supported data types are YAML, JSON, INI, PHP, XML and MD (markdown)

## Frontmatter
A filesystem collection can be defined easily by specifying the path where the collection should be retrieved from, for example:
```yaml
collection:
   source: filesystem?path=data://team/members
```
*Note:* `filesystem` is a shortcut for the `com:pages.model.filesystem` identifier

The `path` parameter defines the location for the filesystem collection and can be templated using the template URI's standard. When a template URI is used, the model state will be used to expand the template URL, for example:
```yaml
collection:
   source: filesystem?path=data://{+path}{/segments*}
   state:
     path: /foo/bar
     segments: ['one', 'two']
```
The resulting URL would be `data://foo/bar/one/`.

For more info on using template URIs for filesystem collections please see: joomlatools/joomlatools-framework#262

### Data path
If the path starts with `data://` it will be loaded through the data registry. See also: [Data](https://github.com/joomlatools/joomlatools-pages/wiki/Data)

## Custom 
The ability to create filesystem collections is provided through extending the `ComPagesModelFilesystem` class. See: https://github.com/joomlatools/joomlatools-pages/blob/0ade451702a23f5c6f5753564883cc1c1261ed72/code/site/components/com_pages/model/filesystem.php