The page file name defines both the content type of the page as the rendering used to process and the page. A page file without a rendering engine is considered a static page and is not pre-processed. Pages support two types of rendering engines the default PHP Engine and the Markdown engine. 

#### Table of contents
- [Content Format](#content-format)
- [Rendering Engine](#rendering-engine)

### Content Type

As is typical with most web platforms, Joomlatools Pages default content type is HTML. This means that when a user requests a page in their browser, for example: `/blog/new-product-launched`, because there is no file extension Pages assumes an HTML page is being requested.

Pages will look for a file that matches the format, in case of `/blog/new-product-launched` it will look for 

````
/pages
 └──blog
    └── new-product-launched.html
`````

If the user requested the type explicitly via `/blog/new-product-launched.html`, Pages would still look for that same file.

#### Other Content Types

Pages is a flexible platform however, and can actually serve up any content type you could wish for (xml, rss, json, pdf, etc.), you just have to provide a way to render it appropriately.

If you were to request a page with a .xml extension, for example: /blog.xml, instead of using the regular blog.html file template to render it, Pages would look for a file called blog.xml. 

Pages offers support for the following content formats

- html => text/html
- txt  => text/plain,
- csv  => text/csv,
- js   => application/javascript
- css  => text/css
- json => application/json
- xml  => text/xml
- rdf  => application/rdf+xml
- atom => application/atom+xml
- rss  => application/xml

### Rendering Engine

An optional second suffix defines the rendering engine that Pages should use to render the page. Out of the box Pages offers support for two rendering engines:

1. PHP Engine: `mypage.html.php`
2. Markdown: `mypage.html.md`