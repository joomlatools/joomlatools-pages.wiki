## Creating an RSS feed 
Joomlatools Pages has a built-in template for RSS feeds. To create your own feed, all you need to do is import the built-in template and define the collection for the pages you want to have included in the feed.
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