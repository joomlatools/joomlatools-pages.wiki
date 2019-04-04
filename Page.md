A page is the fundamental building block of Joomlatools Pages. This is where you write your content to be displayed in the frontend. A page can be one of the following file types:

* HTML (.html)
* PHP (.php)
* Markdown (.md)

Although HTML and PHP files are supported out of the box, Markdown files require an external package in order for it to work. To enable support for Markdown files, run the following commands in the root of your Joomla installation:
```
sudo apt-get install php7.1-ldap
composer require michelf/php-markdown
```

## Page Types
There are three types of pages:
* **Page** (default) - This is the most commonly used and default type, it's used to create a single page.
* [**Collection**](https://github.com/joomlatools/joomlatools-pages/wiki/Page-Collections) - This type represents a paginatable, sortable and searchable list of of pages.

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

## Frontmatter
A page can have a frontmatter. This contains useful information about your page such as the `title`, `description`, `layout`, and so on. A frontmatter begins and ends with triple-dashed lines (`---`). 

```
---

title: Granny Smith
category: Apples

---
```

We'll talk more about this in [Page Objects](https://github.com/joomlatools/joomlatools-pages/wiki/Page-Object).