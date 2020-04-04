## Accessing Joomla articles in Pages
### Accessing Joomla's Content

It's extremely easy to build a collection from a list of articles in Joomla's database. 

The first thing we need to do is to create a [collection](https://github.com/joomlatools/joomlatools-pages/wiki/Collection) that calls the correct table. When we're constructing this, we don't need to use the table prefixes, or 'com_, we can just use 'content' instead of 'com_content'.

TIP: While working with Pages in the early stages, it's very handy to have phpMyAdmin open inspecting the columns of the database table you're working with.

The [Frontmatter](https://github.com/joomlatools/joomlatools-pages/wiki/Page#frontmatter) of the page would look like this:

```
---
collection:
    model: database?table=content
---
```

This tells the page we're going to access data from the com_content table.

NOTE: Frontmatter uses YAML formatting. Indents are done with either 2 or 4 spaces, not tabs. 

### Showing a list of articles.

The easiest first step is to show a list of article names.

If you've already installed Joomlatools Pages, create a new file inside /joomlatools-pages/pages/ called articles.html.php and insert the following:

```
---
collection:
    model: database?table=content
---
<? foreach(collection() as $article): ?>
    <p>Title: <?= $article->title ?></p>
<? endforeach; ?>
```

View yoursite.com/articles in a browser and if Pages has been installed correctly, and you have articles in your database, you will see a list of article titles.

By viewing your database (either via CLI or graphical interface like phpMyAdmin), you will also be able to retrieve additional content by using the column name. For example, if you wanted to retrieve the introtext, it's very easy to add that to the list of fields you want to display:

```
---
collection:
    model: database?table=content
---
<? foreach(collection() as $article): ?>
    <p>Title: <?= $article->title ?></p>
    Introtext: <?= $article->introtext ?>
<? endforeach; ?>
```

### Showing a single article
Showing a single article is not much more difficult, but it does help to become familiar with how [routes](https://github.com/joomlatools/joomlatools-pages/wiki/Routes) work.

To make a route in this case, we need to be able to do the following:

* define that route in the frontmatter
* have something unique to filter on
* create a link using that route, based on the 'articles' collection we've already built

**Defining the route**

Defining the route is a simple addition to the frontmatter:

```
---
route: articles/[digit:id]?
collection:
    model: database?table=content
---
```

This defines 'articles' (the collection we've already created with our articles.html.php file) as the base of the route, with the article ID as the identifier that will build a unique URL path to that article.

'digit' forms part of the [route configuration](https://github.com/joomlatools/joomlatools-pages/wiki/Routes#configuring-routes) and specifies that it only accepts digits as values.

By doing this, we are stating that our individual article pages will follow that route or path.

**Filtering by 'isUnique'**

state()->isUnique(); is a simple statement that filters results if they match a unique index set in the database. To put it simply, in table of articles, the only absolutely reliable column that will contain unique data in each field is the 'id' field. 

It's important to understand that 'isUnique' only works on the entire table. Even if you are filtering the results by another method, unless that field data in that column is unique for the entire table, it won't work.

```
---
route: articles/[digit:id]?
collection:
    model: database?table=content
---
<? if(state()->isUnique()): ?> 
	<h1><?= collection()->title ?></h1>
	<article><?= collection()->introtext ?>
<? else : ?>
    <ul>
	<? foreach(collection() as $article): ?>
       <li><?= $article->title ?></li>
    <? endforeach; ?>
<? endif; ?>
```

The above shows us how to display all articles either as a list, or as an individual article... but it doesn't provide us with the link to get from list items to articles.

**Creating a route**


```
---
route: articles/[digit:id]?
collection:
    model: database?table=content
---
<? if(state()->isUnique()): ?> 
	<h1><?= collection()->title ?></h1>
	<article><?= collection()->introtext ?>
<? else : ?>
    <ul>
	<? foreach(collection() as $article): ?>
       <li><a href="<?= route('articles', ['id' => $article->id]" ?>"><?= $article->title ?></a></li>
    <? endforeach; ?>
<? endif; ?>
```

Let's break down that route in the link:

```<?= route('articles', ['id' => $article->id]" ?>```

We are saying to use the collection 'articles' (which has defined the route pattern in its frontmatter), and then to use the id of the current article data being displayed as the unique identifier in the URL of the single article.

You should now be able to go yoursite.com/articles/1 and see the content from the article with the ID of 1 in your Joomla database.


## Creating a MYSQL view to merge data from Joomla categories and articles 

When using pages to view content from Joomla articles, you'll notice that the *_content table in your database doesn't contain all of the data referenced in the article. 

For example you'll have a category ID, but not the category name or category alias; using just the content table for your collection, you won't be able to show the category that the article belongs, or create a route that uses the category alias.

To solve this, we need to create a view in MySQL which acts as a virtual table and combines data from both the *_content table and the *_categories table.

Using this query (which can be done in PHPMyAdmin) will create the view:

`CREATE VIEW ##_articles AS
SELECT article.*, 
	category.alias AS category_alias,
	category.name AS category_title,
	category.description AS category_description,
FROM ##_content AS article
LEFT JOIN ##_categories AS category ON category.id = article.catid`

What this does is: 

* create a new view called 'articles'
* create new columns called category_alias, category_title, category_description which are mapped to the alias, name and description source table
* Use the content table as the source and all columns from it to create the view
* Add to that view those columns we created above and match the data from the source tables; based on the data in the id column in the category table, and the catid column in the content table, it will populate the matching data from the categories table for each row.

Using this formula, it's possible to extend this out to include other matched data. Adding in usernames is a great example. 



##

[Previous: Debugging](https://github.com/joomlatools/joomlatools-pages/wiki/Debugging) | [Next: Resources](https://github.com/joomlatools/joomlatools-pages/wiki/Resources)