## Page Objects
A page object contains the page [properties](#properties) such as the title, content, layout, etc. A page object can be called in two ways: `$page()` and `$page`.

### 1. The `page()` method.
This can be used to target any active page. If you don't provide a page path, the method will return the current page.

Examples: 
```php
page()->title;                // This returns the title of the current active page.
page('another-page')->title;  // This returns the title of another page, not the current active page.
```

### 2. The `$page` variable. 
This is used only for static pages.

Example:
```php
$page->title;                 // This returns the title of the current active page.
```

## Properties
Page properties are defined in the front matter using YAML. All properties are lowercase and are accessible in the page templates using `$[property]`. The page object supports the following properties: 

#### Example:
```yaml
layout: default
title: The title of the page
description: A super duper description for this page.
category: blog
published: true
date: 01-17-2018 14:30:15
tags: [sample, demo, joomla]
metadata:
    generator: Joomlatools
    keywords: HTML, CSS, XML, JavaScript
    author: John Smith
    robots: noindex, nofollow
access:
    roles: [public]
    groups: [public, guest]
redirect: http://www.joomlatools.com
```
All the frontmatter properties are available as variables in the page except for the the `layout` property which is used to load the layout of the page.

### 1. Name
The name of the page used for example to generate a menu. The name should be one or two words maximum. By default the name is created from the slug.

### 2. Title
The title of the page used in html document metadata

### 3. Description
The description of the page used in the html document metadata

### 4. Date
The date the page was created. If not set, this defaults to the last modified time of the page file on disk.

A date can be specified in different formats:

* Y-M-D H:M:S +/-T; hours, minutes, seconds, and timezone offset are optional.
* M/D/Y H:M:S +/-T; hours, minutes, seconds, and timezone offset are optional.
* D-M-Y H:M:S +/-T; hours, minutes, seconds, and timezone offset are optional.

Dates can be in different formats. The `m/d/y` or `d-m-y` formats are disambiguated by looking at the separator between the various components. If the separator is a slash (/), then the American `m/d/y` is assumed; whereas if the separator is a dash (-) or a dot (.), then the European `d-m-y` format is assumed.

For other formats see: [PHP DateTime Class](http://php.net/manual/en/class.datetime.php#datetime.constants.types)

### 5. Published
Valid values are `true` or `false`. By default, a page is published unless you explicitly set `published: false`. 

### 6. Category
The category for the page. Value should be a string.

### 7. Tags
The tags for the page. Value should be an array.

### 8. Access
The access defines which user can access the page. This has two sub-properties:

* Groups: an array of users groups the user need to be part of. Default: `[public, guest]`
* Roles: an array of access levels the user needs to be part of. Default: `[public]`

If the user is not part of any of the roles and groups, access is denied.

### 9. Metadata
Meta headers allow you to set the standard set of HTML tags for each page as well as OpenGraph, Facebook, and Twitter. Valid value is a named array of headers to set.

### 10. Redirect
Redirects to another internal or external page. Accepts an external URL or a internal path.

### 11. Process
#### Plugins
Processing of the page is an advanced capability. By default, the page will be processed by the content plugins. This behavior can be disabled by setting the `process->plugins` property to `false`. Default is `true`.

Following events are being fired:

* `onContentBeforeDisplay`
* `onContentPrepare`
* `onContentAfterDisplay`

More info: https://docs.joomla.org/Plugin/Events/Content

For each event, the page content is being passed together with the page properties.

Additional process properties can be added in future versions to allow to configure how a page is processed.

#### Caching
The cache can be disabled per page and the cache time can also be set. The time is specified in seconds.

#### Filtering
Additional page filters can be specified. Filters are fired after the page has been rendered. Following filters are available:

* markdown

Possible values:

* `true`: enable caching for the page using default values (default)
* `false`: disables caching for the page
* `x`: enables caching for the page and sets cache time to x seconds

See also: [HTTP Caching](https://github.com/joomlatools/joomlatools-pages/wiki/HTTP-Caching)

#### Decoration
Specify the decoration level which indicates how deep the decoration takes effect. Possible values:

* `0`: only decorate the specific page
* `x`: decorate as deep as x
* `true`: decorate all (default)
* `false`: do not decorate

See also: [Page Decoration](#)

### 12. Layout
This is used to render a page. By default, the built in default layout is used. You can create your own layouts as template overrides and then set them here.

See also: [Layouts](https://github.com/joomlatools/joomlatools-pages/wiki/Layouts)

## Dynamic properties
### 1. Content
The content of the page. Calling this property will trigger the rendering of the page and return the rendered result. If the process of plugins is enabled (default) the content plugin event will also be called.

### 2. Excerpt
The excerpt is the part of the page above the tag. If no tag exists, the excerpt will return empty.

The page object has an additional `text` parameter that gives you access to the text of the page. If the page includes a `<--more -!>`, it will return the text below the tag. The part above the read more tag is accessible using `$page->excerpt`.