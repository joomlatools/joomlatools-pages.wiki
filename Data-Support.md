## Definition
Data are the values that you can use on your pages. These might be values like names, places, product prizes, etc. Data are stored in data files which can be loaded into your page.

## Folder
By default, data files are loaded from `/joomlatools-pages/data`. This folder is configurable and data can be loaded from any URL.

## Formats
Implementation offers support for YAML, JSON, INI, PHP, and XML.

## Method
The `data()` template function receives a relative path or URL to the data file that needs to be loaded.

Example:
* `data('company/team')` would load from `/joomlatools-files/data/company/team.json`
* `data('http://myurl/company/team.json')` would load from this URL
* `data('http://myurl/company/team', 'json')` would load from this URL

A file type is only required when loading from a URL. Otherwise, it's handled transparently. In case the URL doesn't include a file type, it can be specified as the second argument of the data method.

The method returns a `ComPagesDataObject` which can be iterated in the template.

## Methods
### Shuffle
Data can be shuffled by calling the `shuffle()` or `data('testimonials')->shuffle()` methods. These methods works the same as the [PHP shuffle](http://php.net/manual/en/function.shuffle.php).

### Slice
Data can be sliced by calling the `slice($offset, $length = NULL)` method or `data('testimonials')->slice(0, 3)` method. These methods work the same way as [array_slice](http://php.net/manual/en/function.array-slice.php).

### Filter
Data can be filtered by calling the `filter($key, $value = NULL)` method or `data('testimonials')->filter('image')` method. If only a key is specified, all items will be returned for which the key exists and is not NULL. If a value is set, the key will be matched against the value.

## Advanced
### Folders
Inspired by Jekyll you can not only load data from a single file but also data from all files in a folder.

Example: `data('company/members')` 

If `/joomlatools-files/data/company/members/` exists, then all the files in the folder will be loaded and the data merged into one large data object, as an added bonus. This even works if the data types are different so you can mix them up

### List
You can not only load data from a list of locations, either a file or a folder.

Example: `data(['company/members', company/vendors'])` 

All the files and folders will be loaded and appended into one big data object. This even works if the data types are different so you can mix them up.

### Aliases
Inspired by [Jekyll Get](https://github.com/18F/jekyll-get), you can also alias a URL. We use a by-convention approach. Instead of using a config file, you just put the URL as the first line of the data file, the data in the url will then be loaded.

Example:
In file `/joomlatools-files/data/company/team.json` add `http://myurl/company/team.json` on first line.

Use with: `data('company/team')`

This also works when loading from folder, if a file in the folder contains a URL instead of data, the data will be loaded from that URL and merged.

### Ordering
Data can be ordered per folder by adding a .order.[format] file to the folder that specifies the specific ordering of all the data files, both files and directories can be ordered. Type can be any data format: YAML, JSON, INI, PHP, and XML.

Example with YAML:
```
- file1.md
- fileB.md
- folderA
- folderB
```
### Frontmatter
It's possible to inject data dynamically in the page frontmatter. To do that use the following:

* `data://path/to/folder` will fetch the complete data array and inject it, while
* `data://path/to/folder[property]` will inject a specific property.

Notes: This only works for page frontmatter. It doesn't work when using markdown data files that contain frontmatter.

### Notes
* Data objects are cached per request to increase performance, this also means that the data in the object can be changed in request scope.
* If the format is markdown the contents of the file will be available as $data->content.