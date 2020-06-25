We believe task runners should give a simple interface for you to do your magic and get out of the way as much as possible. While Mason comes with many helpers for common tasks, in the end you write pure Javascript code to perform your tasks depending on your needs.

#### Table of contents
- [Mason](#mason)
    - [Installation](#installation)
    - [How it works](#how-it-works)
    - [Running mason](#running-mason)
- [PostCSS](#postcss)

# Mason

## Installation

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
## How it works?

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

## Running Mason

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

# PostCSS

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

