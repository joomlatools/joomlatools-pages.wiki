A static page is the most basic type of page. You will deal with these pages the most during development.

In a blog, the articles are static pages.

## Page variable
Every static page can use the `$page` variable which points to the current active page. This variable contains the page properties such as title, excerpt, content, etc.

**Examples:**
```
$page->title;
$page->excerpt;
$page->content;
```
See more: [Page Object](https://github.com/joomlatools/joomlatools-pages/wiki/Page-Object)
