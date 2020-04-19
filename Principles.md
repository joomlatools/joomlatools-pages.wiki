## Not a static site generator!

Pages is not a **static site generator** (SSG), it's a **page generator** for Joomla inspired by the ideas and concepts of flat-file CMS systems like Grav and Statamic and static site generators like Jekyll, Hugo, Gatsby, etc.

An SSG is a compromise between using a hand-coded static site and a full CMS. You generate an HTML-only website using raw data (such as Markdown files) and templates. The resulting build is transferred to your live server.

SSG have [lots of drawbacks](https://www.sitepoint.com/7-reasons-not-use-static-site-generator/) Pages implements some of the concepts found in SSG's, for example the [collections concept](https://www.sitepoint.com/7-reasons-not-use-static-site-generator/) of Jekyll or the use of [YAML based frontmatter](https://jekyllrb.com/docs/front-matter/) but without any of the drawbacks.

That doesn't make Pages a static site generator. The big difference between an SSG and Pages is that Pages only dynamically re-generates a page when its layout or content has changed.

- In Joomla a page is generated each time it's requested, Joomla doesn't cache the page, which means it needs to generate it on each request.

- In an SSG all pages for the whole site are generated each time the site is being built. Ones build all pages making up the site are uploaded to a web server. 

**Pages however works in a dynamic, smart and lazy way** it re-generates cached pages only if the layout, or the data on the page as changed. This means pages are re-generated less frequent the using a SSG and there are no additional drawbacks or complexity in needing to re-upload it to a server. Its just works!

## How does Pages work?

At the core of Pages everything evolves around data. Pages offers support for 4 different data sources:

1. Filesystem
2. Database
3. Webservice
4. PHP (Joomla Component) 

Pages data layer can interface with any other component in 3 different ways:

- By directly getting data out of the database tables from those components
- By creating a database view that joins different database tables
- By creating a custom collection (using PHP code) to interface with the API of a component.

The build in webservice layer offers out of the box support for [JSONAPI v1](https://jsonapi.org/) with full CRUD support making it very easy to connect to external applications, or even making a pages setup into a [Headless CMS](https://en.wikipedia.org/wiki/Headless_content_management_system).