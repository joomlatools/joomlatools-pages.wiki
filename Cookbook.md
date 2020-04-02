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