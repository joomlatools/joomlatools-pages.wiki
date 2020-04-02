OpenGraph makes it so much easier and more convenient to share your pages on social networks such as Facebook and Twitter. With Joomlatools Pages, OpenGraph support is provided out-of-the-box. You can also override or define custom tags for [OpenGraph](http://ogp.me/#metadata) and [Twitter Cards](https://developer.twitter.com/en/docs/tweets/optimize-with-cards/overview/markup) from within your pages.

**Table of Contents**
* [Default Properties](#default-properties)
* [Custom Properties](#custom-properties)
* [Global Properties](#global-properties)
* [Disabling OpenGraph](#disabling-opengrapg)
* [Using Twitter Cards](#using-twitter-cards)


## Default properties

Default properties are taken from the page frontmatter.

* `og:type` defaults to `website`
* `og:image` defaults to `page >> image`
* `og:title` defaults to `page >> title`
* `og:description` defaults to `page >> summary`
* `og:url` defaults to the page URL

To add OpenGraph metadata to a page you need to define, at least, both the `og:type` and `og:image` properties.

## Custom properties
Properties can be added, or custom values for defaults can be defined, by specifying them in the page frontmatter `metadata`

Example:
```yaml
metadata:
   'og:type': article  
   'og:author': john doe
```

## Global properties
Default and additional properties can be configured and added in your [configuration file](https://github.com/joomlatools/joomlatools-pages/wiki/Configuration) using the `metadata` config option.

Example:
```php
return array(
   'metadata' => [
        'og:site_name' => 'Joomlatools',
        'og:image'     => '/images/default_card.jpg',
        'twitter:site' => '@joomlatools',
        'twitter:card' => 'summary_large_image',
     ]
);
```

The image should be a site absolute image path or an URL. If it's a path, the path will be transformed into an URL when the metadata is being rendered.

## Disabling OpenGraph
OpenGraph support can be disabled by setting the `'og:type'` metadata property to false.

```php
return array(
   'metadata' => [
        'og:type'  => false
     ]
);
```

## Using Twitter Cards
We make use of the OpenGraph properties supported by Twitter. For more info, please see [this guide](https://developer.twitter.com/en/docs/tweets/optimize-with-cards/overview/markup).

Specific Twitter properties need to be defined either in the page frontmatter or in the global configuration.

##

[Previous: Metadata](https://github.com/joomlatools/joomlatools-pages/wiki/Metadata) | [Next: Examples](https://github.com/joomlatools/joomlatools-pages/wiki/Page-Examples)