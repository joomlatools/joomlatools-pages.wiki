## What is Joomlatools Pages?

Joomlatools Pages is a static content generator for [Joomla](http://www.joomla.org) inspired by the ideas 
and concepts of flat-file CMS systems like [Jekhyll]( https://jekyllrb.com), [Grav](https://getgrav.org/), etc. Pages takes your html content or renders Markdown, Twig, Joomla templates, ... spits out the result and injects it in your site.

## Why Joomlatools Pages?

For the rebuild of [Joomlatools.com](http://joomlatools.test/blog/services/introducing-our-brand-new-website) we needed a solution that allowed us to easily include static content into the site. 

Using or modules would make the site very hard to manage and comes with many challenges, developing a custom component would be too much overhead. Pages solves this in an elegant and  simple way, and not to mention it's super fast too!

## What can Joomlatools Pages do?

A lot! Joomlatools pages is more then just a static content generator, pages:

- ... includes a new PHP based template system that with supporting hierarchical layouts and partials, making it very easy to re-use templates and build more complex website designs.

- ... offers a very simple and powerful way to use structured data files, with support for YAML, JSON, INI, PHP, XML and even MD (markdown).

- ... can retrieve content from local (filesystem, database) and remote sources. Very easily get data out of any (Joomla) database table and or even from a headless CMS, or webservice.

- ... can create modules on the fly and insert them into any module position defined by your template, and makes it possible to define new module positions on the fly.

- ... will automatically create Opengraph and Twitter metadata tags and add them to your page, helping to improve SEO.

- ... cures moduli-tis with a complete new mechanism for template overrides that allows to decorate the output any any component on one or more Joomla pages, allowing to add modules, or other content around the components output.

- ... has advanced support for html caching, with out of the box support for CDN's like CloudFlare.

- ... has a completely re-build routing system to create internal links and handle external redirects.

And the best of all ... **doesn't need a database** to work, everything happens through the filesystem.

## Who is Joomlatools Pages for?

Joomlatools Pages is for website developers and designers who create bespoke Joomla sites and have experience with html, markdown, etc.

## Roadmap

We are currently working on:

- v0.10: [Multi-site support](https://github.com/joomlatools/joomlatools-pages/issues/116) and PR [#117](https://github.com/joomlatools/joomlatools-pages/pull/117)
- next: [Form support](https://github.com/joomlatools/joomlatools-pages/issues/80) 

More ideas for future versions can be found in [the backlog](https://github.com/joomlatools/joomlatools-pages/issues?q=is%3Aopen+is%3Aissue+milestone%3ABacklog)

## Requirements

* Joomla 3.6.5 
* PHP7 or newer

## Installation

Go to the root directory of your Joomla installation in command line and execute this command:

```
composer require joomlatools/pages --ignore-platform-reqs
```

Note: You need to use the --ignore-platform-reqs flag if not the installation will fail due to a mismatch in the platform constraint. Joomla's requires PHP 5.3.10 as minimum while Joomlatools Pages is set to minimum PHP7

## Contributing

Joomlatools Pages is an open source, community-driven project. Contributions are welcome from everyone. 
We have [contributing guidelines](CONTRIBUTING.md) to help you get started.

## Contributors

See the list of [contributors](https://github.com/joomlatools/joomlatools-pages/contributors).

## License

Joomlatools Pages is open-source software licensed under the [GPLv3 license](LICENSE.txt).

