Joomlatools Pages comes with page filters which allow you to process the content of a page.  The filters are defined in the page frontmatter and apply to the **page**, its **layout**, and any **partials** that are loaded within the page itself. 

Some filters are enabled by default while others need to be specified in the page frontmatter in order to be activated.

**Table of Contents**
* [Inline partial](#inline-partial)
* [Content Plugins](#content-plugins)
* [Table of contents](#table-of-contents)
* [Code highlighter](#code-highlighter)
* [Multiple filters](#multiple-filters)

## Inline Partial
To render an inline partial, that has a different format from the current page's format, use the `<ktml:partial>` tag and specify the format. This can, for example, be used to render a piece of Markdown inline.

Example:
```html
<ktml:partial format="md">
    Markdown goes here...
</ktml:partial> 
```
*Note:* Partial rendering is enabled by default and doesn't need to be added to the page filters.

See also: [Templates > Partials](https://github.com/joomlatools/joomlatools-pages/wiki/Partials)

## Content Plugins
To pass content to the content plugins for processing, wrap the content in a `<ktml:plugins>[...]</ktml:plugins>` block. 

Example:
```html
<ktml:plugins>
    Content goes here
</ktml:plugins> 
```
The content is passed to the following plugin events:
* `onContentBeforeDisplay`
* `onContentPrepare`
* `onConntentAfterDisplay`

The result is returned and the `<ktml:plugins></ktml:plugins>` block is replaced with the result.

Plugin processing needs to be enabled by adding the `plugins` filter to the `process:filters` list in the page frontmatter.
```yaml
process:
  filters: plugins
```

## Table of contents
Generate a table of contents (toc) from a page's HTML headers by adding a `<ktml:toc>` tag to the page. By default, the toc will use `<h1>` to `<h6>`. The min and max headers can be configured using the min and max attributes. `<ktml:toc min="2" max="4">` will only use the headings `<h2>`,`<h3>`,`<h4>`.

Dynamic anchors are added to the header tags automatically using [anchor.js](https://www.bryanbraun.com/anchorjs/).

The table of contents filter needs to be enabled by adding the `toc` filter to the `process:filters` list in the page frontmatter.
```yaml
process:
  filters: toc
```
Note: The TOC filter will only create links from within the `<article>` tag of a page.

## Code highlighter
To use the code highlighter either use:

1. The default Markdown approach using triple backticks (```` ``` ````)
2. The advanced way using [fenced code blocks](https://michelf.ca/projects/php-markdown/extra/#fenced-code-blocks). This is a feature of PHP Markdown Extra.
3. The html way using `<pre><code class="[language]"></code></pre>`. The default language is PHP.

Code highlighting needs to be enabled by adding the `highlight` filter to the `process:filters` list in the page frontmatter.
```yaml
process:
  filters: highlight
```

The highlighter uses the [Atom One Light](https://github.com/highlightjs/highlight.js/blob/master/src/styles/atom-one-light.css) style.

## Multiple Filters
To use more than one template filter, wrap the set in square brackets:
```yaml
process:
  filters: [toc, highlight]
```

##

[Previous: Page](https://github.com/joomlatools/joomlatools-pages/wiki/Page) | [Next: Metadata](https://github.com/joomlatools/joomlatools-pages/wiki/Metadata)