Pages is built to work with any Joomla template out of the box and this will probably be the way you get started. If however you need more control or you are a designer who prefers to create a custom designs Pages also offers the option to build a custom `theme` either for your whole site or only for specific pages.

#### Table of contents
- [Basics](#basics)
- [Theme structure](#theme-structure)
- [Including assets](#including-assets)
- [Process CSS with Mason](#process-css-with-Mason)

## Basics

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

Go to your `/joomlatools-pages/theme` folder and run `$ mason` to generate the `mason.js` file for your theme. 
### How it works?

Open the `mason.js` file in this folder and examine it. The most important part is this line:

```javascript
await mason.css.process(`${projectPath}/input.css`, `${projectPath}/output.css`, {});
```

There is a lengthy explanation in the file itself but to summarize here:

* `mason.css.process` will run your CSS file (`input.css`) through a PostCSS pipeline. 
* By default it runs the file through: 
    * [Tailwind](https://tailwindcss.com/)
    * [autoprefixer](https://github.com/postcss/autoprefixer)
    * [postcss-preset-env](https://github.com/csstools/postcss-preset-env)
    * [cssnano](https://github.com/cssnano/cssnano) (for minification) 
* It generates `output.css` (second parameter) and `output.min.css` 
* You can adjust the configuration for each step by passing the third options parameter. For example: 

```javascript
await mason.css.process(`${projectPath}/input.css`, `${projectPath}/output.css`, {
 tailwind: {
   theme: {
     screens: {
       sm: '640px',
       md: '768px',
       lg: '1024px',
       xl: '1280px',
     },
   }
 }
}); 

``` 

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
