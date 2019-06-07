## What is Joomlatools Pages?

Joomlatools Pages is a static content generator for [Joomla](http://www.joomla.org) inspired by the ideas 
and concepts of flat-file CMS systems like [Jekyll]( https://jekyllrb.com), [Grav](https://getgrav.org/), etc. 

Pages takes your HTML or Markdown-based content and churns through layouts to create a static page, then injects that back into your site.  Throughout that process, you can tweak how you want the site URLs to look, what data gets displayed in the layout, and more.

## Why Joomlatools Pages?

For the rebuild of [Joomlatools.com](http://joomlatools.test/blog/services/introducing-our-brand-new-website) we needed a solution that would allow us to easily include, and update, static content into our site. Using Joomla modules would make the site very hard to manage. Pages solves this in an elegant and simple way, not to mention it's super fast too!

## What can Joomlatools Pages do?

A lot! Joomlatools Pages is more than just a static content generator, Pages:

- ... includes a new PHP based template system, supporting hierarchical layouts and partials, making it very easy to re-use templates and build more complex website designs.

- ... offers a very simple and powerful way to use structured data files, with support for YAML, JSON, INI, PHP, XML and even MD (markdown).

- ... can retrieve content from local (filesystem, database) and remote sources. Very easily get data out of any (Joomla) database table and or even from a headless CMS, or webservice.

- ... can create modules on the fly and insert them into any module position defined by your template, Pages also makes it possible to define new module positions on the fly.

- ... will automatically create Opengraph and Twitter meta data tags and add them to your page, helping to improve SEO.

- ... cures module-itis with a new mechanism for template overrides that lets you decorate the output in any component, on one or more Joomla pages, allowing to add modules or other content around the component's output.

- ... has advanced support for HTML caching, with out-of-the-box support for CDNs.

- ... has a completely re-built routing system to create internal links and handle both internal and external redirects.

And best of all ... Pages **doesn't need a database** to work, everything happens through the filesystem.

## Who is Joomlatools Pages for?

Joomlatools Pages is for website developers and designers who create bespoke Joomla sites and have experience with HTML, Markdown, etc.

## Requirements

* Joomla 3.6.5 
* PHP7 or newer

## Installation

Go to the root directory of your Joomla installation in the command line and execute this command:

```
composer require joomlatools/pages --ignore-platform-reqs
```

Note: You need to use the `--ignore-platform-reqs` flag if not the installation will fail due to a mismatch in the platform constraint. Joomla requires PHP 5.3.10 as a minimum while Joomlatools Pages is set to minimum PHP7

## Contributing

Joomlatools Pages is an open source, community-driven project. Contributions are welcomed from everyone. 
We have [contributing guidelines](CONTRIBUTING.md) to help you get started.

## Contributors

See the list of [contributors](https://github.com/joomlatools/joomlatools-pages/contributors).

## License

Joomlatools Pages is open-source software licensed under the [GPLv3 license](LICENSE.txt).

