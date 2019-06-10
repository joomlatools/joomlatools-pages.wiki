#### Table of contents
- [RSS Feed](#rss-feed)
- [XML Sitemap](#xml-sitemap) 

## RSS feed 
Joomlatools Pages has a built-in template for RSS feeds. To create your own feed, create a page for the feed and import the built-in template and define the collection for the pages you want to have included in the feed.

For example, to create a feed of all blog posts in the '/pages/blog' directory add following page `/pages/blog/index.rss.php`

```yaml
---
title: My Site Blog 
summary: There's lots happening on my site, our blog will keep you up-to-date.
collection:
   state:
        path: blog
        recurse: false
        limit: 20
        sort: date
        order: desc
        collection: false
visible: false
---

<?= import('com:pages.pages.newsfeed.rss'); ?>
```

## XML Sitemap
Joomlatools Pages has a built-in template for sitemaps. To create your own sitemap, all you need to do is create a page for the sitemap, import the built-in template and define the collection for the pages you want to have included in the sitemap.

For example, to create a sitemap of all pages in your site, add following page `/pages/sitemap.xml.php`

```yaml
---
title: Sitemap
collection:
    state:
        path: .
        limit: 0
        sort: date
        order: desc
        recurse: false
visible: false
---

<?= import('com:pages.pages.sitemap.xml'); ?>
```

### Adding pages to the sitemap
By default, all pages will be added to the sitemap. To exclude a certain page from the sitemap, simply add `robots: noindex` to the page's frontmatter.
```yaml
---
title: My Page
robots: noindex
---
```

If you wish to define robots in your metadata you need to define it as an array
```yaml
metadata:
    robots: [noindex, nofollow]
```