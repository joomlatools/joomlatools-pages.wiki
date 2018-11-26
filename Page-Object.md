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

## File Naming
The file extension should be the layout format. An optional suffix should include the template engine used to render the page.

### Static page
A static page will be included as is.

* `mypage.html`
* `mypage.json`

### Dynamic page
A dynamic page will be rendered using the specified template engine

* `mypage.html.php` (php engine)
* `mypage.html.md` (markdown engine)

## Properties
### 1. Title
The title of the page used in html document metadata

### 2. Description
The description of the page used in the html document metadata

### 3. Date
The date the page was created. If not set, this defaults to the last modified time of the page file on disk.

A date can be specified in different formats:

* Y-M-D H:M:S +/-T; hours, minutes, seconds, and timezone offset are optional.
* M/D/Y H:M:S +/-T; hours, minutes, seconds, and timezone offset are optional.
* D-M-Y H:M:S +/-T; hours, minutes, seconds, and timezone offset are optional.

Dates can be in different formats the m/d/y or d-m-y formats are disambiguated by looking at the separator between the various components: if the separator is a slash (/), then the American m/d/y is assumed; whereas if the separator is a dash (-) or a dot (.), then the European d-m-y format is assumed.

For other formats see: [http://php.net/manual/en/class.datetime.php#datetime.constants.types](http://php.net/manual/en/class.datetime.php#datetime.constants.types)

### 4. Published
Valid values are `true` or `false`. By default, a page is published unless you explicitly set `published: false`. 

### 5. Category
The category for the page. Value should be a string.

### 6. Tags
The tags for the page. Value should be an array.

### 7. Access
The access defines which user can access the page. This has two sub-properties:

* Groups: an array of users groups the user need to be part of. Default: `[public, guest]`
* Roles: an array of access levels the user needs to be part of. Default: `[public]`

If the user is not part of any of the roles and groups, access is denied.

### 8. Metadata
Meta headers allow you to set the standard set of HTML tags for each page as well as OpenGraph, Facebook, and Twitter. Valid value is a named array of headers to set.

### 9. Redirect
Redirects to another internal or external page. Accepts an external URL or a internal path.

### 10. Process
Processing of the page is an advanced capability. By default, the page will be processed by the content plugins. This behavior can be disabled by setting the `process->plugins` property to `false`. Default is `true`.

Following events are being fired:

* `onContentBeforeDisplay`
* `onContentPrepare`
* `onContentAfterDisplay`

More info: https://docs.joomla.org/Plugin/Events/Content

For each event, the page content is being passed together with the page properties.

Additional process properties can be added in future versions to allow to configure how a page is processed.

### 11. Layout
This is used to render a page. By default, the built in default layout is used. You can create your own layouts as template overrides and then set them here.

## Methods
### 1. Content
The content of the page. Calling this property will trigger the rendering of the page and return the rendered result. If the process of plugins is enabled (default) the content plugin event will also be called.

### 2. Excerpt
The excerpt is the part of the page above the tag. If no tag exists, the excerpt will return empty.