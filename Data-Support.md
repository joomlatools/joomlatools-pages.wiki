### Folder
By default data files are loaded from `/joomlatools-pages/data`. This folder is configurable and data can be loaded from any URL.

### Formats
Implementation offers support for YAML, JSON, INI, PHP, and XML. Other data formats could be added if needed.

### Method
There is a new `data()` template function available which receives a relative path or URL to the data file that needs to be loaded.

#### Example:
* `data('company/team')` would load from `/joomlatools-files/data/company/team.json`
* `data('http://myurl/company/team.json')` would load from this URL
* `data('http://myurl/company/team', 'json')` would load from this URL

A file type is only required when loading from a URL. Otherwise, it's handled transparently. In case the URL doesn't include a file type, it can be specified as the second argument of the data method.

The method returns a `ComPagesDataObject` which can be iterated in the template.

## Advanced
### Folders
Inspired by [Jekyll](https://jekyllrb.com/docs/datafiles/), you can not only load data from a single file but also data from all files in a folder.

#### Example:
`data('company/members')` if the `/joomlatools-files/data/company/members/ exists`, then all the files in the folder will be loaded and the data merged into one large data object. As an added bonus, this even works if the data types are different so you can mix them up.

### Aliases
Inspired by [Jekyll Get](https://github.com/18F/jekyll-get), you can also alias a URL. We use a by-convention approach. Instead of using a config file, you just put the URL as the first line of the data file, the data in the url will then be loaded.

#### Example:
In file `/joomlatools-files/data/company/team.json` add `http://myurl/company/team.json` on first line.

Use with: `data('company/team')`

This also works when loading from folder, if a file in the folder contains a URL instead of data, the data will be loaded from that URL and merged.

#### Notes
Data objects are cached per request to increase performance, this also means that the data in the object can be changed in request scope.