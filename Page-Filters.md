Joomlatools Pages comes with page filters which allow you to process the content of a page.  The filters are defined in the page frontmatter and apply to the page, its layout, and any partials that are loaded within the page itself. Some filters are enabled by default while others need to be specified in the page frontmatter to be activated.

**Contents**
* [Inline partial](#inline-partial)
* [Modules](#modules)
* [Plugins](#plugins)
* [Table of contents](#table-of-contents)
* [Code highlighter](code-highlighter)
* [Multiple filters](multiple-filters)

## Partial
To render an inline partial, that's different from the current page format, use the `<ktml:partial>` tag and specify the format. This can for example by used to render a piece of markdown inline.

Example:
```html
<ktml:partial format="md">
    Markdown goes here...
</ktml:partial> 
```
*Note:* Partial rendering is enabled by default and doesn't need to be added to the page filters.

See also: [Templates > Partials](https://github.com/joomlatools/joomlatools-pages/wiki/Partials)

## Module
This filter allows you to dynamically inject content into any Joomla module position or define your own module positions on the fly. You can create your own modules and module positions, or you can instantiate modules by name. 

To insert your module, all you need to do is use the following code:

`<ktml:module position="[position]">[content]</ktml:module>`

where `[position]` is the name of the position and `[content]` is the content you wish to insert.

*Note:* Module rendering is enabled by default and doesn't need to be added to the page filters.

## Plugins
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
Generate a table of contents (toc) from a page's HTML headers by adding a `<ktml:toc>` tag to the page. By default, the toc will use h1 to h6. The min and max headers can be configured using the min and max attributes. `<ktml:toc min="2" max="4">` will only use the headings 2,3,4.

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