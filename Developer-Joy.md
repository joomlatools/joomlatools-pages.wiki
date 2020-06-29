Joomlatools Pages is opinionated software. Understanding its principles and whatnot will help fine-tune your intuition and help you understand how to take advantage of its efficiencies.

# Beyond simply working, we’re aiming for Joy

Pages is not just about being great for creating Web Sites or Micro-Services with Joomla. We’re focusing on more than the feature set: **we make sure that every feature works well, simply, with little to no configuration, in the most intuitive way possible**. It should be trivial to develop simple things, and easy to develop the more complex ones.

We’ve looked for the most useful tools and libraries web ecosystem, we’ve made sure they all work together, that every use-case is covered, that out-of-the-box configuration is the most sensible, that every error helps you to resolve it. More than productivity: **using Pages should be enjoyable**.

## Unified Configuration

Gone are the days of a thousand configuration files and formats. We’re aiming for cohesion, so a single configuration file is all it takes for Pages applications to configure every single setting and extension. Not only that, but we’ve made sure that every configurable option has the most useful and sensible defaults so you can get started with no configuration whatsoever.

## Opinionated but Nimble

We get it: there are a thousand ways to write the same code. Every company has traditions about how a project should be structured, and that can be fine. But it makes it really hard to write simple documentation, to onboard new developers, and to make things simple.

Pages is an **opinionated system**. We strive for smart defaults and patterns that help speed up workflow, enforce consistency, and make it easy to share code between projects and with other developers. 

Following these conventions will make switching between multiple sites trivial, eliminating the learning curve. You’ll know right where everything is.

Sometimes these conventions don’t fit, or you have your own way of doing things you’re already perfectly happy with. That’s fine. Our conventions can usually be configured, overridden, or ignored.

> Tip! Don’t break convention unless you have a really, really good reason. Like integrating with an existing Laravel app or when porting a site from another platform.

## Live Fluent Coding

One of the major productivity problems that face most Joomla developers is traditional PHP development workflow. For most web developers this will generally be:

_Write Code →  Compile → Refresh Browser → Repeat_

This can be a major drain on productivity, as the asset compile often take a few seconds or more. Pages aims to solve this problem with its [Live Coding that comes with Joomlatools Mason](https://github.com/joomlatools/joomlatools-pages/wiki/Using-Mason). When running in development mode the workflow is simply:

_Write Code → Repeat_

This will work out of the box, with no special setup required. This works for php files, application config, and static resources.

## Not a Static Site Generator

Pages is not a **static site generator** (SSG), it's a **page generator** for Joomla inspired by the ideas and concepts of flat-file CMS systems like Grav and Statamic and static site generators like Jekyll, Hugo, Gatsby, etc.

An SSG is a compromise between using a hand-coded static site and a full CMS. You generate an HTML-only website using raw data (such as Markdown files) and templates. The resulting build is transferred to your live server.

SSG have [lots of drawbacks](https://www.sitepoint.com/7-reasons-not-use-static-site-generator/) Pages implements some of the concepts found in SSG's, for example the [collections concept](https://www.sitepoint.com/7-reasons-not-use-static-site-generator/) of Jekyll or the use of [YAML based frontmatter](https://jekyllrb.com/docs/front-matter/) but without any of the drawbacks.

That doesn't make Pages a static site generator. The big difference between an SSG and Pages is that Pages only dynamically re-generates a page when its layout or content has changed.

- In Joomla a page is generated each time it's requested, Joomla doesn't cache the page, which means it needs to generate it on each request.

- In an SSG all pages for the whole site are generated each time the site is being built. Ones build all pages making up the site are uploaded to a web server. 

**Pages however works in a dynamic, smart and lazy way** it re-generates cached pages only if the layout, or the data on the page as changed. This means pages are re-generated less frequent the using a SSG and there are no additional drawbacks or complexity in needing to re-upload it to a server. Its just works!

## Data Comes First

At the core of Pages **everything evolves around data**. Pages has the ability to adapt to any datastore and currently offers support for 3 different data sources that can be used, no PHP code required:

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

## A Box of LEGO Bricks

You may be used to content management systems (like Joomla) and platforms that have a long list of explicit pre-built features, or plugins that provide these features, like photo galleries, hero images, and so on.

Pages takes a different approach, that when combined with our “Bring Your Own HTML” core approach, enables you to build almost anything, like a box full of LEGO bricks.

## Stick to the Code

Pages is **not a product**, it's a project for developers, integrators and hackers alike. Our goal is to help developers increase their own productivity and help make to create more powerful websites and web applications with Joomla.

We let the code do the talking. We favour incubating our ideas into working code while trying to avoid long winded discussions. The code will always have the last word.

##

[Previous: Quick Start](https://github.com/joomlatools/joomlatools-pages/wiki/Quick-Start) | [Next: Folder Structure](https://github.com/joomlatools/joomlatools-pages/wiki/Folder-Structure)