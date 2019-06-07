Joomlatools Pages offers three ways to generate URl's: Pages, Routes and Redirects. Page URL's are generated for you out of the box, routes allow you to customise the URL's and define multiple URL's for a single page and redirects allow you to direct a url to a different url.

#### Table of Contents
* [Pages](#pages)
* [Routes](#routes)
* [Redirects)(#redirects)

## Pages

Pages are a literal representation of your site’s URL structures. Each Page lives in hierarchy among other Pages. Together they form a logical tree structure made of parents, children, and siblings.

Each page has its own slug, in a hierarchical structure the slugs of each pages combined create create the page URL. Example:

````
/pages
  ├── menu.html.php
      ├── specials.html.php 
      └── wine-list.html.php
````

Because of that parent/child relationship, the following URLs are now available on the site, each with its own unique content.

- http://example.com/menu
- http://example.com/menu/specials
- http://example.com/menu/wine-list

### Page Slugs

The slugs used to generate the URL are based on the page file name. To change the page slug, simply change the filename to match it. 

Slugs are primarily used to make URLs more user-friendly, easy to remember, and help your users know what to expect before clicking a link. Search engines will rank pages higher if the search word is in the URL.

## Page Canonical 
A canonical URL is always created for a page (even if the canonical route is used). This ensures clean self-referential URL's. Pages handles this out of the box for you.

See also: [Using Rel Canonical on All Pages for Duplicate Content Protection](http://www.thesempost.com/using-rel-canonical-on-all-pages-for-duplicate-content-protection/)

## Routes
Routes are rules that map URL patterns to pages. They might be explicitly defined — like an exact URL pointing to an exact page — or they might contain variables to create dynamic routing rules. 

See also: [URL's and Routing > Routing](https://github.com/joomlatools/joomlatools-pages/wiki/Routing) 

## Redirects

Joomlatools Pages supports 2 methods of redirecting. “External” (ie. permanent) redirects, and "Internal" (ie. temporary) redirects.

Redirect can be defined either in the page frontmatter or in the configuration. Through the configuration it's possible to create routed redirects that will match multiple url's.

See also: [URL's and Routing > Redirects](https://github.com/joomlatools/joomlatools-pages/wiki/Redirects) 

