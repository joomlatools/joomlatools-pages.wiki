## What is Joomlatools Pages?

***Joomlatools Pages is a very fast [_just-in-time_ **page generator**](https://github.com/joomlatools/joomlatools-pages/discussions/655) and flexible framework that makes building websites with any CMS, API, or database [fun again](https://github.com/joomlatools/joomlatools-pages/wiki/Developer-Joy). It can be installed in Joomla as a component, or be used standalone.***

It's written in PHP and inspired by the ideas and concepts of flat-file CMS systems like [Grav](https://getgrav.org/) and [Statamic](statamic.com), static site generators like [Jekyll]( https://jekyllrb.com), [Hugo](https://gohugo.io), [Gatsby](https://www.gatsbyjs.org/) and Headless CMS system like [Strapi](https://strapi.io/) and [Prismic](https://prismic.io/) etc. 

Make no mistake, Pages is **not** a static site generator (SSG), Pages works in a _dynamic, lazy and smart_ way. A page is just in time dynamically generated, cached and only re-generated when its content or layout has changed.

> Pages is more than a page generator, _it's an engine for creating websites_, combining the power of a dynamic web application, with the performance of a static site generator. 

Pages takes your custom HTML/CSS/JS and churns through layouts to create a page. Throughout that process, you can tweak how you want the page to look, what data gets displayed in the layout, all that is required is a little bit of PHP logic to bring it all together.

Pages is **datasource agnostic**, your data can come from anywhere, for example you could use, a Joomla component, a database table, a headless CMS or even a webservice like [Airtable](https://airtable.com) or [Google Sheets](https://www.google.com/sheets/about/).

Pages can both be installed in Joomla and be used standalone, it's 100% compatible with every Joomla template, and also offers it's own very powerful [theme'ing system](https://github.com/joomlatools/joomlatools-pages/wiki/Themes). 

We built it to be your perfect buddy, and [bring joy to web development](https://github.com/joomlatools/joomlatools-pages/wiki/Developer-Joy), it doesn't get in your way and it's always there if you need it.

## Why Joomlatools Pages?

For the rebuild of [Joomlatools.com](http://joomlatools.com/blog/services/introducing-our-brand-new-website) we needed a solution that would allow us to easily include, and update, content on our site. Using Joomla would make the site very hard to manage. Pages solves this in an elegant and simple way, not to mention it's super fast and easy to work with too!

## What can Joomlatools Pages do?

A lot! Joomlatools Pages is more than just a page generator, Pages:

- ... includes a new [PHP based template system](https://github.com/joomlatools/joomlatools-pages/wiki/Templates), supporting hierarchical layouts and partials, making it very easy to re-use templates and build more complex website designs.

- ... offers a very simple and powerful way to use [structured data files](https://github.com/joomlatools/joomlatools-pages/wiki/Data), with support for YAML, JSON, INI, PHP, XML and even MD (markdown).

- ... can retrieve content from local (filesystem, database) and remote [sources](https://github.com/joomlatools/joomlatools-pages/wiki/Collection). Very easily get data out of any (Joomla) database table and or even from a headless CMS, or webservice.

- ... can create [modules](https://github.com/joomlatools/joomlatools-pages/wiki/Modules) on the fly and insert them into any module position defined by your template, Pages also makes it possible to define new module positions on the fly.

- ... will automatically create [Opengraph](https://github.com/joomlatools/joomlatools-pages/wiki/OpenGraph) and Twitter meta data tags and add them to your page, and has out of the box support for [canonical url's](https://github.com/joomlatools/joomlatools-pages/wiki/Links#canonical) helping to improve SEO.

- ... cures module-itis with a new mechanism for template overrides that lets you [decorate the output in any component](https://github.com/joomlatools/joomlatools-pages/wiki/Decoration), on one or more Joomla pages, allowing to add modules or other content around the component's output.

- ... has advanced support for [HTTP caching](https://github.com/joomlatools/joomlatools-pages/wiki/Caching#3-http-caching), with out-of-the-box support for CDN' and build in support for [static caching](https://github.com/joomlatools/joomlatools-pages/issues/389) through Apache or Nginx and incremental cache revalidation and regeneration through the [Mason cache revalidator](https://github.com/joomlatools/joomlatools-pages/pull/435)

- ... reduces pages transition time in the Browser by [prefetching pages in the background](https://github.com/joomlatools/joomlatools-pages/pull/285) either right before the user clicks on a link, or when a link becomes visible in the viewport. 

- ... has a completely re-built [routing system](https://github.com/joomlatools/joomlatools-pages/wiki/Routes) to create internal links and handle both internal and external redirects.

- ... comes with [multisite](https://github.com/joomlatools/joomlatools-pages/wiki/Multisite) and [multilingual](https://github.com/joomlatools/joomlatools-pages/wiki/Routes#show-the-same-page-for-english-french-and-german) making it super easy to create different micro-sites, landing pages squeeze pages in multiple languages with a single Joomla installation! 

- ... allows you to use any [Joomla template](https://github.com/joomlatools/joomlatools-pages/pull/269) and/or gives you full control over you site design through custom [themes](https://github.com/joomlatools/joomlatools-pages/wiki/Themes). Choose per page what template to use, or roll your own! Easy as that.

And best of all ... Pages **doesn't need a database** to work, everything happens through the filesystem.

## Who is Joomlatools Pages for?

Joomlatools Pages is for (lonely and extremely lazy) website developers and designers who create bespoke Joomla sites and have experience with HTML, JSON, Markdown and are in need of a like-minded buddy. If you know how to use [notepad](https://notepad-plus-plus.org/) you can work with Pages, knowledge of PHP is not required to get started.

## Contributing

Joomlatools Pages is an open source, community-driven project. Contributions are welcomed from everyone. 
We have [contributing guidelines](https://github.com/joomlatools/joomlatools-pages/wiki/Community#ways-to-contribute) to help you get started.

## Contributors

See the list of [contributors](https://github.com/joomlatools/joomlatools-pages/contributors). Get your own name in the list and earn eternal fame!

## License

The [software](https://github.com/joomlatools/joomlatools-pages) _free as in freedom_ open-source software licensed under the [GPLv3 license](LICENSE.txt). The [documentation](https://github.com/joomlatools/joomlatools-pages/wiki) is  licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc/4.0/">Creative Commons Attribution-NonCommercial 4.0 International License</a>.

