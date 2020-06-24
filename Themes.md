Pages is built to work with any Joomla template out of the box and this will probably be the way you get started. For designers who prefer to create a custom design Pages also offers the option to build a custom `theme` either for your whole site or only for specific pages.

#### Table of contents
- [Basics](#basics)
- [Theme structure](#theme-structure)
- [Including assets](#including-assets)

## Bascis

Themes in Pages are quite simple and they allow you to customize your site’s presentation. Themes package up assets and stylesheets in a way that can be overridden by your site’s content.

You are 100% free to choose how to generate your CSS. We typically use [Tailwind](https://tailwindcss.com/) to generate our CSS files, but there is nothing stopping you from using [SCSS](https://sass-lang.com/), [Less](http://lesscss.org/), or even regular CSS. It simply comes down to your own personal preferences.

## Structure 

There are no set rules regarding the structure of a Pages theme. We prefer the following default:

````
/theme
  ├── css
  ├── js
  ├── fonts
  └── images
````

## Including assets

Theme assets can very easily be included in your site using the `theme://` url alias. Pages will replace this on the fly with the correct path to your theme folder. For example:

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

