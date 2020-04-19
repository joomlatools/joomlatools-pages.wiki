Joomlatools Pages is opinionated software. Understanding its principles and whatnot will help fine-tune your intuition and help you understand how to take advantage of its efficiencies.

## Opinionated but Configurable

Pages is an **opinionated system**. We strive for smart defaults and patterns that help speed up workflow, enforce consistency, and make it easy to share code between projects and with other developers. 

Following these conventions will make switching between multiple sites trivial, eliminating the learning curve. You’ll know right where everything is.

Sometimes these conventions don’t fit, or you have your own way of doing things you’re already perfectly happy with. That’s fine. Our conventions can usually be configured, overridden, or ignored.

> Tip! Don’t break convention unless you have a really, really good reason. Like integrating with an existing Laravel app or when porting a site from another platform.

## Not a Static Site Generator

Pages is not a **static site generator** (SSG), it's a **page generator** for Joomla inspired by the ideas and concepts of flat-file CMS systems like Grav and Statamic and static site generators like Jekyll, Hugo, Gatsby, etc.

An SSG is a compromise between using a hand-coded static site and a full CMS. You generate an HTML-only website using raw data (such as Markdown files) and templates. The resulting build is transferred to your live server.

SSG have [lots of drawbacks](https://www.sitepoint.com/7-reasons-not-use-static-site-generator/) Pages implements some of the concepts found in SSG's, for example the [collections concept](https://www.sitepoint.com/7-reasons-not-use-static-site-generator/) of Jekyll or the use of [YAML based frontmatter](https://jekyllrb.com/docs/front-matter/) but without any of the drawbacks.

That doesn't make Pages a static site generator. The big difference between an SSG and Pages is that Pages only dynamically re-generates a page when its layout or content has changed.

- In Joomla a page is generated each time it's requested, Joomla doesn't cache the page, which means it needs to generate it on each request.

- In an SSG all pages for the whole site are generated each time the site is being built. Ones build all pages making up the site are uploaded to a web server. 

**Pages however works in a dynamic, smart and lazy way** it re-generates cached pages only if the layout, or the data on the page as changed. This means pages are re-generated less frequent the using a SSG and there are no additional drawbacks or complexity in needing to re-upload it to a server. Its just works!

## Data Comes First

At the core of Pages everything evolves around data. Pages has the ability to adapt to any datastore and currently offers support for 3 different data sources that can be used, no PHP code required:

1. Filesystem 
2. Database (MySQL)
3. Webservice

The build in webservice layer can talk to any webservice and supports, XML, JSON, CSV, PHP, INI, YAML, and even HTML. On top of that it offers out of the box support for [JSONAPI v1](https://jsonapi.org/) with full CRUD support making it very easy to connect to external applications, or even making a pages setup into a [Headless CMS](https://en.wikipedia.org/wiki/Headless_content_management_system).

Additionally, Pages data layer can interface with any other Joomla component in 3 different ways:

- By directly getting data out of the database tables from those components
- By creating a database view that joins different database tables
- By creating a custom collection (using PHP code) to interface with the API of a component.

## Bring Your Own HTML

Pages doesn't enforce layout, specific HTML, or any styles of its own. That’s up to you (or a Joomla template or a Pages theme) to provide.

Every Pages setup — just like every fingerprint, person, and company in the world — is unique. This is not a platform for the generic web. This is a tool used to build your dreams.

## LEGO Bricks

You may be used to content management systems (like Joomla) and platforms that have a long list of explicit pre-built features, or plugins that provide these features, like photo galleries, hero images, and so on.

Pages takes a different approach, that when combined with our “Bring Your Own HTML” core approach, enables you to build almost anything, like a box full of LEGO bricks.

## Stick to the code

Pages is a project for developers, integrators and hackers alike. It's is not a product, it's not being sold, nor does not try to solve user problems. Our goal is to help developers increase their own productivity and help make to create more powerful websites and web applications with Joomla.

We let the code do the talking. We favour incubating our ideas into working code while trying to avoid long winded discussions. The code always has the last word.

We realise that developers are inherently lazy, especially when creating documentation. We are no different. We try to write simple yet powerful APIs that speaks for themselves. Our code should be as readable as a good book

##

[Previous: Quick Start](https://github.com/joomlatools/joomlatools-pages/wiki/Quick-Start) | [Next: Folder Structure](https://github.com/joomlatools/joomlatools-pages/wiki/Folder-Structure)