If a layout is defined in the page front matter of a page, it is loaded from the `/layouts` folder. If no layout is defined, the default layout that is part of the component is loaded.

### Loading layouts
The layout is a relative path and can include subfolders. 

#### Example:
```yaml
layout: file
layout: folder/file
```
The layout follows the same naming conventions as the page, and is auto-discovered. The specific template engine is loaded based on the filename suffix.

### Layout front matter
A layout can have front matter. The front matter becomes available as PHP variables in the layout. The 'page' variable is reserved and cannot be used in the front matter.

### Layout inheritance
When a layout specifies another layout, it means the content of the first layout will be injected into the `ktml:content` tag of the second layout. As an analogy, think of Russian dolls that fit into each other. Each layout fits into another layout that it specifies. See: [https://jekyllrb.com/tutorials/convert-site-to-jekyll/#how-layouts-work](https://jekyllrb.com/tutorials/convert-site-to-jekyll/#how-layouts-work)

At the same time, the front matter of the layouts will be merged. If an inner layout specifies the same variable as an outer layout, the outer layout will receive the value defined in the inner layout. This allows to use front matter to dynamically adjust the behavior of the outer layout.