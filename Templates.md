Joomlatools Pages has its own template engine designed to make complex things simple. It does most of the hard work when it comes to fetching, formatting, filtering, and displaying your content.  

If you know even just a little PHP and HTML, you’ll understand the basics rather quickly.

#### Table of contents
- [Naming](#naming)
- [Types](#types)
   - [Page](#page)
   - [Layout](#layout)
   - [Partial](#partial)
- [Functions](#functions)
- [Helpers](#helpers)
- [Modules](#modules)

## Naming

A template name is a relative path and can include subfolders, example `file` or `'file/folder`. A template follows the same [naming conventions as the page](https://github.com/joomlatools/joomlatools-pages/wiki/Page-Naming), and is auto-discovered. The specific template engine is loaded based on the filename suffix.

The file extension should be the template format, suffixed with the template engine used to render the layout.

* `template.html.php` (php engine)
* `template.html.md` (markdown engine)

## Types

### Page

A page is the fundamental building block of Joomlatools Pages and is a special type of template. This is where you write your content to be displayed in the frontend.

By default, pages files are loaded from `/pages` directory.  They have the ability to create URLs based on how they are arranged in your folder tree.

See also: [[Page]]

### Layout

Layouts are templates that wrap around your content. They allow you to have the source code for your template in one place so you don’t have to repeat things like your navigation and footer on every page.

Layouts live in the `/layouts` directory. The convention is to have a base template called default.html and have other layouts inherit from this as needed.

See also: [Templates > Layouts](https://github.com/joomlatools/joomlatools-pages/wiki/Layouts)

### Partial

Partials are generally small and reusable chunks of template code. You can build sections of a page and reuse them on different pages without the need to repeat yourself. In other words, partials help you keep your templates clean and [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself).

Partials can live anywhere. The convention is to have a base load them from the '/partials' directory, but you can include them anywhere you want. 

See also: [Templates > Partials](https://github.com/joomlatools/joomlatools-pages/wiki/Partials)

## Functions

Template functions help you to easily customise your template. Functions are only supported for the PHP engine. Of course, you can also use any PHP function in your templates.

See also: [Templates > Functions](https://github.com/joomlatools/joomlatools-pages/wiki/Functions)

## Helpers

A helper is a simple function that can be used in any template and will generate HTML for you. Most helpers have parameters that allow you to customise them and they return html to be included in your template.

See also: [Templates > Helpers](https://github.com/joomlatools/joomlatools-pages/wiki/Helpers)

## Modules

Joomlatools Pages has built-in support for Joomla Modules, with Pages modules no longer need to be instantiated and managed through the Joomla Module Manager.

Pages can create custom module positions, allowing you to dynamically inject content into any module position and can instantiate installed modules on the fly, passing in module parameters.

See also: [Templates > Modules](https://github.com/joomlatools/joomlatools-pages/wiki/Modules)