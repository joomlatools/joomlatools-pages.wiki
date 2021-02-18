#### Table of contents
- [HTML Page](#html-page)
- [Markdown Page](#markdown-page)
- [PHP Page](#page-page) 

## HTML Page

file: `/joomlatools-pages/pages/hello.html`

````
---
title: A HTML page
summary: This page is a static HTML page.
---

<h2>Hello World</h2>

<p>Hello World from HTML!</p>
````

## Markdown Page

file: `/joomlatools-pages/pages/hello.html.md`

````
---
title: A Markdown page
summary: This page is rendered by the Markdown engine.
---

## Hello World

Hello World from Markdown!
````

## PHP Page

file: `/joomlatools-pages/pages/hello.html.php`

````
---
title: A PHP page
summary: This page is rendered by the PHP engine.
---

<h2><?= $title ?></h2>

<? $greeting = 'Hello World' ?>

<?= sprintf('%s from PHP', $greeting); ?>
````

##

[Previous: OpenGraph](https://github.com/joomlatools/joomlatools-pages/wiki/OpenGraph) | [Next: Templates](https://github.com/joomlatools/joomlatools-pages/wiki/Templates)