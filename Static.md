A static page is the most basic type of page. You will be dealing with a lot of static pages in development. In a blog, the articles are static pages.

## Static page object
Every static page can use the `$page` variable which points to the current active page. This variable contains the page properties such as title, excerpt, content, etc.

**Examples:**
```
$page->title;
$page->excerpt;
$page->content;
```

