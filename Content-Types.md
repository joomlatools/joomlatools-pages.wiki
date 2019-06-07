### Default Content Type

As is typical with most web platforms, Joomlatools Pages default content type is HTML. This means that when a user requests a page in their browser, for example: `/blog/new-product-launched`, because there is no file extension Pages assumes you are requesting an HTML page. 

Pages will look for a file that matches the content type, in case of `/blog/new-product-launched` it will look for 

````
/pages
 └──blog
    └── new-product-launched.html
`````

If the user requested the type explicitly via `/blog/new-product-launched.html`, Pages would still look for that same file.