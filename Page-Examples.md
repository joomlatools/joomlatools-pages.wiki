#### Table of contents
- [HTML Page](#html-page)
- [Markdown Page](#markdown-page)
- [PHP Page](#page-page) 

## HTML Page

file: `/joomlatools-pages/pages/index.html`

````
---
title: A html page
summary: This page is a static html page.
---

<h2>Hello World</h2>

<p>Hello World from Markdown!</p>
````

## Markdown Page

file: `/joomlatools-pages/pages/index.html.md`

````
---
title: A Markdown page
summary: This page is rendered by the Markdown engine.
---

## Hello World

Hello World from Markdown!
````

## PHP Page

file: `/joomlatools-pages/pages/index.html.php`

````
---
title: A PHP page
summary: This page is rendered by the PHP engine.
---

<h2>Hello World</h2>

<? $greeting = 'Hello World from PHP' ?>
<?= $greeting ?>
````