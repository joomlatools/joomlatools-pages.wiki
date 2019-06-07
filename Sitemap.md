## Creating the sitemap
Joomlatools Pages has a built-in template for sitemaps. To create your own sitemap, all you need to do is import the built-in template.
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

## Adding pages to the sitemap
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