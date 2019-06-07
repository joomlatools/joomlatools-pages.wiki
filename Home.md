## What is Joomlatools Pages?

Joomlatools Pages is a static content generator for [Joomla](http://www.joomla.org) inspired by the ideas 
and concepts of flat-file CMS systems like [Jekhyll]( https://jekyllrb.com), [Grav](https://getgrav.org/), etc. 

Pages takes your HTML or Markdown based content, and it churns through layouts to create a static page and inject that back in your site.  Throughout that process you can tweak how you want the site URLs to look, what data gets displayed in the layout, and more.

## Why Joomlatools Pages?

For the rebuild of [Joomlatools.com](http://joomlatools.test/blog/services/introducing-our-brand-new-website) we needed a solution that allowed us to easily include and update static content into our site. Using Joomla modules would make the site very hard to manage. Pages solves this in an elegant and  simple way, and not to mention it's super fast too!

## What can Joomlatools Pages do?

A lot! Joomlatools pages is more then just a static content generator, pages:

- ... includes a new PHP based template system, supporting hierarchical layouts and partials, making it very easy to re-use templates and build more complex website designs.

- ... offers a very simple and powerful way to use structured data files, with support for YAML, JSON, INI, PHP, XML and even MD (markdown).

- ... can retrieve content from local (filesystem, database) and remote sources. Very easily get data out of any (Joomla) database table and or even from a headless CMS, or webservice.

- ... can create modules on the fly and insert them into any module position defined by your template, and makes it possible to define new module positions on the fly.

- ... will automatically create Opengraph and Twitter metadata tags and add them to your page, helping to improve SEO.

- ... cures moduli-tis with a new mechanism for template overrides that allows to decorate the output any any component on one or more Joomla pages, allowing to add modules, or other content around the components output.

- ... has advanced support for html caching, with out of the box support for CDN's.

- ... has a completely re-build routing system to create internal links and handle internal and external redirects.

And the best of all ... **doesn't need a database** to work, everything happens through the filesystem.

## Who is Joomlatools Pages for?

Joomlatools Pages is for website developers and designers who create bespoke Joomla sites and have experience with html, markdown, etc.

## Roadmap

#### Planned

- v0.11: [Form support](https://github.com/joomlatools/joomlatools-pages/issues/80) 

#### Released

- v0.10 - Multi-site [#121](https://github.com/joomlatools/joomlatools-pages/issues/121)
- v0.9 - Opengraph [#89](https://github.com/joomlatools/joomlatools-pages/issues/89)
- v0.8 - Filesystem, database, remote collections [#77](https://github.com/joomlatools/joomlatools-pages/issues/77)
- v0.7 - Bug fixes [#62](https://github.com/joomlatools/joomlatools-pages/issues/62)
- v0.6 - Routing and dynamic collections [#57](https://github.com/joomlatools/joomlatools-pages/issues/57)
- v0.5 - Performance improvements [#53](https://github.com/joomlatools/joomlatools-pages/issues/53)
- v0.4 - Page decoration[#42](https://github.com/joomlatools/joomlatools-pages/issues/42)
- v0.3 - Http Caching [#23](https://github.com/joomlatools/joomlatools-pages/issues/23)
- v0.2 - Collections [#20](https://github.com/joomlatools/joomlatools-pages/issues/20)
- v0.1 - Initial release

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

