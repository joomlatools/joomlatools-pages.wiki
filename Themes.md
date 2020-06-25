Pages is built to work with any Joomla template out of the box and this will probably be the way you get started. If however you need more control or you are a designer who prefers to create custom designs Pages also offers the option to build a custom `theme` either for your whole site or only for specific pages.

#### Table of contents
- [Basics](#basics)
- [Theme structure](#theme-structure)
- [HTML document layout](#html-document-layout)
- [Including static assets](#including-static-assets)
- [Process CSS with Mason](#process-css-with-Mason)

## Basics

Themes in Pages are quite simple and they allow you to customize your site’s presentation. Themes package up assets and stylesheets in a way that can be overridden by your site’s content.

You are 100% free to choose how to generate your CSS. We typically use [Tailwind](https://tailwindcss.com/) to generate our CSS files, but there is nothing stopping you from using [SCSS](https://sass-lang.com/), [Less](http://lesscss.org/), or even regular CSS. It simply comes down to your own personal preferences.

## Structure 

There are no set rules regarding the structure of a Pages theme. You can use any structure you like. We prefer the following default:

````
/theme
  ├── css
  ├── js
  ├── fonts
  └── images
````

##  HTML document layout

Pages offers complete complete control over the generated HTML and can run outside of the context of Joomla. To do so you need to generate a complete HTML document. Pages will detect the presence of a `<html>` element and will output the page directly, and not forward it to Joomla for further processing.

To make this easy you can use following HTML5 document layout.  

```php
<!DOCTYPE html>
<html xmlns:og="http://opengraphprotocol.org/schema/" lang="<?= language() ?>" dir="<?= direction() ?>" vocab="http://schema.org/">
<head>
    <meta charset="utf-8"/>
    <base href="<?= url(); ?>" />

    <ktml:title>
    <ktml:meta>
    <ktml:link>
    <ktml:style>
    <ktml:script>

    <title><?= title() ?></title>

</head>

<body>

<ktml:content>

</body>
</html>
```

Put it in `/joomlatools-pages/layouts/document.html.php` and then include it in your pages frontmatter as follows:

```yaml
---
layout: document
---
```

**NOTE1:** Do not edit this document layout. Pages will automatically replace the `<ktml>`placeholders for you, and set the `language` and `direction` attributes based on you page frontmatter. You include additional scripts, and stylesheets through your pages, and additional layouts. 

**NOTE2:** This layout is being moved into the core as part of 0.19 release. For more info see following PR [Extension template locator #369](https://github.com/joomlatools/joomlatools-pages/pull/369)

## Including static assets

Theme assets can very easily be included in your site using the `theme://` url alias. Pages will replace this on the fly with the correct base path to your theme folder. For example:

#### Javascript 

````html
<script src="theme://js/scripts.js"></script>
````
#### Stylesheet

````html
<link href="theme://css/styles.css" rel="stylesheet" />
````
#### Image

````html
<link href="theme://images/favicon.png" rel="icon" type="image/png" />
````

## Process CSS with Mason

### What is Mason?

Joomlatools Mason is a batteries-included NodeJS task runner. It comes as a single binary with all dependencies included to perform common tasks for web development. Mason also doesn't pull in any files to your project folder. It's a portable binary that you can run from anywhere.

### Why use Mason?

We believe task runners should give a simple interface for you to do your magic and get out of the way as much as possible. While Mason comes with many helpers for common tasks, in the end you write pure Javascript code to perform your tasks depending on your needs.

### Installation

```shell script
brew install joomlatools/mason/mason
```

or

```shell script
npm i -g @joomlatools/mason
```

Copy the following into `/joomlatools-pages/theme/mason.js` 

```js
const mason = require('@joomlatools/mason-tools-v1');

async function css() {
  await mason.css.process(`input.css`, `output.css`, {});
}

module.exports = {
  version: '1.0',
  tasks: {
    css,
    watch: {
      path: ['.'],
      callback: async (path) => {
        if (path.endsWith('input.css')) {
          await css();
        }
      },
    },
  },
};

```
### How it works?

The most important part is this line:

```javascript
await mason.css.process(`input.css`, `output.css`, {});
```

In summary:

* `mason.css.process` will run your CSS file (`input.css`) through a PostCSS pipeline. 
* By default it runs the file through: 
    * [Tailwind](https://tailwindcss.com/)
    * [autoprefixer](https://github.com/postcss/autoprefixer)
    * [postcss-preset-env](https://github.com/csstools/postcss-preset-env)
    * [cssnano](https://github.com/cssnano/cssnano) (for minification) 
* It generates `output.css` (second parameter) and `output.min.css` 
* You can adjust the configuration for each step by passing the third options parameter. For example you can add a tailwind property with the contents of your tailwind.config.js file or set the stage option for postcss-preset-env to determine which CSS features to polyfill:

```javascript
await mason.css.process(`input.css`, `output.css`, {
  tailwind: {
    theme: {
      screens: {
        sm: '640px',
        md: '768px',
        lg: '1024px',
        xl: '1280px',
      },
    }
  },
  postcssPresetEnv: {
    stage: 2 // default is 2 (A Working Draft championed by a W3C Working Group.)
  }
}); 

``` 

#### PostCSS

`postcss-preset-env` is Babel for CSS. It allows you to write CSS using modern and future syntax and transpiles that code to CSS which is widely supported by most browsers. Sounds simple, right?

For example, this allows developers to use CSS variables in their regular CSS code. Depending on the config, postcss-preset-env includes regular values alongside CSS variables as fallback for browsers that do not support CSS variables.

**Code**

````css
.cta:hover {
  background-color: var(--color__cta--darker);
  color: var(--color__secondary);
}
```

**Result**

![](https://res.cloudinary.com/practicaldev/image/fetch/s--8f4_85a---/c_limit%2Cf_auto%2Cfl_progressive%2Cq_auto%2Cw_880/https://thepracticaldev.s3.amazonaws.com/i/u68aqybwbyc3ux5ncl6n.JPG)

**Config**

I want to cover only the most used and most important config options, and those are **stage**,** features** and **browsers**. You can check the list of all options in the docs.

### Running Mason

You can run `mason` from the command line. Run `mason inspect` to see what options are available.

```shell script
$ mason inspect 
```

You can run the default tasks by just running `mason`. This will run CSS compilation and watch for changes. 

```shell script
$ mason
  ✔ Running css…
  ⠙ Watching for changes…
```
