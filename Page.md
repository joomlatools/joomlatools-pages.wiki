A page is the fundamental building block of Joomlatools Pages. This is where you write your content to be displayed in the frontend. A page can be one of the following file types: HTML (.html), PHP (.php), Markdown (.md)

#### Table of contents
- [File Naming](#file-naming)
    - [Content Format](#content-format)
    - [Rendering Engine](#rendering-engine)
- [Frontmatter](#frontmatter)
- [Template Functions](#template-functions)

## File Naming
The file extension should include the content type and an optional suffix to define the template engine used to process and the page.

- mypage.html _(static html page)_
- mypage.json _(static json page)_
- mypage.html.php _(html page, to be processed by the php engine)_
- mypage.html.md  _(html page, to be processed by the markdown engine)_

### Content Type

As is typical with most web platforms, Joomlatools Pages default content type is HTML. This means that when a user requests a page in their browser, for example: `/blog/new-product-launched`, because there is no file extension Pages assumes an HTML page is being requested.

Pages will look for a file that matches the format, in case of `/blog/new-product-launched` it will look for 

````
/pages
 └──blog
    └── new-product-launched.html
`````

If the user requested the type explicitly via `/blog/new-product-launched.html`, Pages would still look for that same file.

#### Other Content Types

Pages is a flexible platform however, and can actually serve up any content type you could wish for (xml, rss, json, pdf, etc.), you just have to provide a way to render it appropriately.

If you were to request a page with a .xml extension, for example: /blog.xml, instead of using the regular blog.html file template to render it, Pages would look for a file called blog.xml. 

Pages offers support for the following content formats

- html => text/html
- txt  => text/plain,
- csv  => text/csv,
- js   => application/javascript
- css  => text/css
- json => application/json
- xml  => text/xml
- rdf  => application/rdf+xml
- atom => application/atom+xml
- rss  => application/xml

### Rendering Engine

An optional second suffix defines the rendering engine that Pages should use to render the page. Out of the box Pages offers support for two rendering engines:

1. PHP Engine: `mypage.html.php`
2. Markdown: `mypage.html.md`

## Frontmatter

The headers (alternatively known as frontmatter) at the top of a page are completely optional, you do not need them at all for a page to display. 

The page frontmatter contains useful information about your page such as the `title`, `description`, `layout`, and so on.  The frontmatter block begins and ends with triple-dashed lines (`---`).

Page properties are defined in the front matter using YAML. All properties are lowercase and are accessible in the page templates using `$[property]`.

#### Default properties

The page object supports the following built-in properties: 

```yaml
----
layout: default
name: Page
title: The title of the page
summary: A super duper summary for this page.
slug: The slug of the page used in URLs
content: The content of the page
text: The text of the page
excerpt: The excerpt of the page
image: An image for the page
date: 01-17-2018 14:30:15
author: The author of the page
published: true
category: ''
redirect: http://www.joomlatools.com
access:
    roles: [public]
    groups: [public, guest]
metadata:
    generator: Joomlatools
    keywords: HTML, CSS, XML, JavaScript
    author: John Smith
    robots: noindex, nofollow
process: 
     filters: []
collection: false
direction: rtl
---
```
All the frontmatter properties are available as variables in the page except for the the `layout` property which is used to load the layout of the page.

#### Custom properties

Custom properties can be defined in the frontmatter and become available in the page. If the page is part of a collection the property can also be used as a filter (See: [Page > Collections > Filtering](https://github.com/joomlatools/joomlatools-pages/wiki/Page-Collection#filtering))

### Layout
This is used to render a page. By default, the built-in default layout is used. You can create your own layouts as template overrides then set them here.

See also: [Layouts](https://github.com/joomlatools/joomlatools-pages/wiki/Layouts)

### Name
The name of the page used for example to generate a menu. The name should be one or two words maximum. By default, the name is created from the slug.

### Title
The title of the page used in html document metadata, and for [Opengraph](https://github.com/joomlatools/joomlatools-pages/wiki/OpenGraph) metadata.

### Summary
The summary of the page. If no metadata description is defined the summary will be used for the metadata description.

### Slug

The slug is used when generating URLs for the page. If no slug is defined a slug is created from the page title. 

### Content
The rendered content of the page. If the page hasn't been rendered yet, the content will be empty.

### Text

A page has an additional `text` parameter that gives you access to the text of the page. If the page includes a `<--more -!>`, it will return the text below the tag. 

### Excerpt
The excerpt is the part of the page above the `<--more -!>` tag. If no tag exists, the excerpt will return empty.

### Image

The image for the page. Can be an absolute internal path or an external URL. The image is used in the [Opengraph metadata](https://github.com/joomlatools/joomlatools-pages/wiki/OpenGraph)

### Date
The date the page was created. If not set, this defaults to the last modified time of the page file on disk.

A date can be specified in different formats:

* Y-M-D H:M:S +/-T; hours, minutes, seconds, and timezone offset are optional.
* M/D/Y H:M:S +/-T; hours, minutes, seconds, and timezone offset are optional.
* D-M-Y H:M:S +/-T; hours, minutes, seconds, and timezone offset are optional.

Dates can be in different formats. The `m/d/y` or `d-m-y` formats are disambiguated by looking at the separator between the various components. If the separator is a slash (/), then the American `m/d/y` is assumed; whereas if the separator is a dash (-) or a dot (.), then the European `d-m-y` format is assumed.

For other formats see: [PHP DateTime Class](http://php.net/manual/en/class.datetime.php#datetime.constants.types)

#### Dynamic date properties

A page also has the following dynamic date properties:

- `year`
- `month`
- `day`

They give easy access to the year, month and day.

### Author

The author of the page

### Published
Valid values are `true` or `false`. By default, a page is published unless you explicitly set `published: false`. 

### Category
The category for the page. For collections, the category reflects the directory that the page is in.

### Access
The access defines which user can access the page. This has two sub-properties:

* Groups: an array of users groups the user needs to be part of. Default: `[public, guest]`
* Roles: an array of access levels the user needs to be part of. Default: `[public]`

If the user is not part of any of the roles and groups, access is denied.

### Metadata
Meta headers allow you to set the standard set of HTML tags for each page as well as OpenGraph, Facebook, and Twitter. Valid value is a named array of headers to set.

See also: [Opengraph](https://github.com/joomlatools/joomlatools-pages/wiki/Opengraph)

### Redirect
Redirects to another internal or external page. Accepts an external URL or an internal path.

See also: [Routing > Redirects](https://github.com/joomlatools/joomlatools-pages/wiki/Redirects)

### Process

#### Cache
The cache can be disabled per page and the cache time can also be set. The time is specified in seconds.

Possible values:

* `true`: enable caching for the page using default values (default)
* `false`: disables caching for the page
* `x`: enables caching for the page and sets cache time to x seconds

See also: [Caching](https://github.com/joomlatools/joomlatools-pages/wiki/HTTP-Caching)

#### Filters
Additional page filters can be specified. Filters are fired after the page has been rendered. 

See also [Filters](https://github.com/joomlatools/joomlatools-pages/wiki/Page-Filters)

#### Decoration
Specify the decoration level which indicates how deep the decoration takes effect. 

Possible values:

* `0`: only decorate the specific page
* `x`: decorate as deep as x
* `true`: decorate all (default)
* `false`: do not decorate

See also: [Decoration](https://github.com/joomlatools/joomlatools-pages/wiki/Decoration)

### Collection
A collection is a list of data items which is retrieved from a specific source: pages, filesystem, database, or webservice.

See also: [Collection](https://github.com/joomlatools/joomlatools-pages/wiki/Page-Collection)

### Direction
Specifies the base direction that text should be displayed in. Some languages are read from left to right, while others are read from right to left.

Possible values:
* `auto` : the default value
* `rtl` : right-to-left
* `ltr` : left-to-right

Note: `auto` is supported by all HTML5-capable browsers. With this setting, the browser automatically detects the main language on the page and sets the appropriate direction.

## Template Functions

If you want to get information about a page, you can use the `page()` template function. This method retrieves the page object which contains the page [properties](#properties) such as title, content, layout, etc.



Examples: 
```php
page()->title;                // Return the title of the current page.
page('path/to/page')->title;  // Return the title of another page, not the current page.
```

You can use the `page()` function with any arguments to retrieve the active page, from any template or layout.

See also: [Templates > Functions](https://github.com/joomlatools/joomlatools-pages/wiki/Functions)



