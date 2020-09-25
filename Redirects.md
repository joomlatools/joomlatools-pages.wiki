Joomlatools Pages supports two methods of redirecting. "External" (ie. permanent) redirects, and "Internal" (ie. temporary) redirects. Both have their specific uses.

Redirects can be defined either in the page frontmatter or in the configuration. Through the configuration, it's possible to create routed redirects that will match multiple URLs. 

#### Table of Contents
* [Defining Redirects](#defining-redirects)
* [Routing Redirects](#routing-redirects)
* [Internal Redirects (307)](#internal-redirects)
* [External Redirects (301)](#external-redirects)

## Defining Redirects

Redirects can be defined in your configuration or in the page frontmatter. 

### Page Frontmatter

To redirect a specific page you can set the `redirect` property to the internal path or the external URL to redirect the page too.

```yaml
----
redirect: path/to/page
---
```

### Configuration

In the configuration redirects can be configured using the `redirects` setting and uses the format: `array('/path' => '/target')`. The target can be both an internal path, or an external URL.

````php
'redirects' => [
   '/path/to/foo' => '/path/to/other/foo'  //internal
   '/path/to/bar' => 'https://example.com/path/to/bar' //external  
]
````

See also: [Configuration > Routing Options](https://github.com/joomlatools/joomlatools-pages/wiki/Configuration#routing-options)

A path and/or target can be dynamic in which case named path arguments will be replaced in the target (if they exist).

*Example:* 

````php
'redirects' => [
  '/oldblog/[digit:year]' => '/newblog/[:year]' //internal
]
````

````php
'redirects' => [
  '/oldblog/[digit:year]' => 'https://example.com/newblog/[:year]' //external
]
````

See also: [URLs and Linking > Routes > Configuring Routes ](https://github.com/joomlatools/joomlatools-pages/wiki/Routes#configuring-routes)

## Internal Redirects

An internal redirect is a dummy, easy to remember URL that sends a "temporarily gone" 307 signal to the search engines, which in effect tells them "This URL has moved for now, but keep it around and keep crawling it because it will likely be coming back pretty soon".

Example: 

```yaml
----
redirect: path/to/page
---
```

### Use cases 

A perfect use case would be to create an example.com/promo URL that redirects you to `example.com/blog/2016/09-this-months-promo`. You can change this redirect to any URL, any time, and never have to update your marketing material, advertising buy, and so on.

### Best Practices
Internal routes are temporary 307s and should not be used as permanent redirects, to generate a permanent redirect always use a fully qualified URL. 

## External Redirects

An external redirect is a permanent 301 redirect from one URL to another. It sends the page visitors and search engines to a different URL than the one they originally typed into their browser or selected from a search engine results page. 

These redirects also link various URLs under one umbrella so search engines rank all of the addresses based on the domain authority from inbound links. 

```yaml
----
redirect: http://example.com/path/to/page
---
```

### Use cases

- To rebrand or rename a website with a different URL
- To direct traffic to a website from other URLs owned by the same organisation

### Best Practices
Browsers cache 301 redirects aggressively, so use these accordingly. Ideally, 301 redirects should be handled via rules in a .htaccess file or nginx conf rule. Server level redirects are faster because the requests don’t have to run Pages to find where to send the request to.
``

##

[Previous: Routes](https://github.com/joomlatools/joomlatools-pages/wiki/Routes) | [Next: Configuration](https://github.com/joomlatools/joomlatools-pages/wiki/Configuration)