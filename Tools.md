This includes an overview of research notes and ideas for Pages that could potentially be implemented in the core or through an extension. For ideas being considered for implementation in the core please see the [Ideas board](https://github.com/joomlatools/joomlatools-pages/projects/2).

#### Table of contents
- [Web Scraping](#1-web-scraping)
- [Form Builder](#2-form-builder)
- [Data Visualisation](#3-data-visualisation) 
- [Content Editing](#4-content-editing)
- [Headless CMS](#5-headless-cms)
- [Headless Ecommerce](#6-headless-ecommerce)
- [Automation](#7-automation)
- [Ajax Navigation](#8-ajax-navigation)
- [Graph QL](#9-graph-ql)
- [Cloud Database](#10-cloud-database)
- [Javascript libraries](#11-javascript-libraries)
- [Image Transformations](#12-image-transformations)
- [Tailwind](#13-tailwind)

## 1. Web Scraping

Allow importing of content from other sites through a web scraper.

#### To CSV

- https://webscraper.io/

#### To API

- https://www.octoparse.com/
- https://www.scraperapi.com/
- https://www.parsehub.com/
- https://apify.com/
- https://www.diffbot.com/
- https://scraperbox.com/

### Other

- https://www.agenty.com/
- https://www.proxiesapi.com/
- https://www.scrapingdog.com/
- https://www.include.ai/

#### From Article

- https://github.com/scotteh/php-goose
- https://github.com/andreskrey/readability.php
- https://github.com/Elephant418/Markdownify
- https://microlink.io


### Open source

- https://scrapy.org/ (python)
- https://github.com/FriendsOfPHP/Goutte (php)
- https://metascraper.js.org/#/

=> https://www.scraperapi.com/blog/the-10-best-web-scraping-tools/

## 2. Form Builder

#### Resources: 

- https://json-schema.org/
- https://github.com/mozilla-services/react-jsonschema-form
- https://github.com/kevinchappell/formBuilder
- https://github.com/kiho/react-form-builder
- https://github.com/json-editor/json-editor
- https://laraform.io/  ++
- https://airephp.com/

## 3. Data Visualisation

- https://redash.io/integrations/
- https://datatables.net/
- https://handsontable.com/
- https://www.dynatable.com
- https://gridjs.io/
- https://codepen.io/tommyia/pen/GRoJMey?utm_source=alpinejs&utm_medium=email

#### Google Charts

- https://developers.google.com/chart
- https://developers.google.com/chart/interactive/docs/querylanguage

#### Also investigate OctoSQL:

Possible solution to query json, csv and mssql
See: https://github.com/cube2222/octosql

Also: http://calcite.apache.org and https://drill.apache.org/

#### JSONAPI client side implementations

- https://orbitjs.com
- https://github.com/alex94cp/superagent-jsonapify
- https://github.com/twg/devour

##### Client side javascript db

- https://github.com/typicode/lowdb
- https://github.com/louischatriot/nedb

#### Serverless database

- https://fauna.com/
- https://www.unbounded.cloud/

#### Metrics 

- https://quickmetrics.io/

#### Other

- https://immudb.io/

## 4. Content editing 

#### Markdown editors

- https://github.com/nhn/tui.editor
- https://github.com/prosemirror
- https://mdown.now.sh/
- https://github.com/pandao/editor.md
- https://ckeditor.com/docs/ckeditor5/latest/features/markdown.html
- https://remark.js.org/
- https://useiceberg.com/

#### Other

- https://telescope.ac/
- https://tumult.com/whisk/
- https://lexical.dev/
- https://docs.archbee.io/slate

#### Real-time

- https://tinacms.org/
- https://codox.io/

#### Block based editor

- https://www.drupal.org/project/gutenberg
- https://imperavi.com/article/
- https://froala.com/pages/
- https://editablejs.com/

#### Content editable

- https://editorjs.io/
- https://ckeditor.com/docs/ckeditor5/latest/examples/builds/inline-editor.html
- https://github.com/livingdocsIO/editable.js
- https://github.com/basecamp/trix
- https://getcontenttools.com/
- https://imperavi.com/redactor/
- https://quilljs.com/
- https://github.com/ianstormtaylor/slate


## 5. Headless CMS

Implement support for one or more headless cms systems, best candidates would be systems supporting JSON API and/or Graph SQL.

#### Others

- https://prismic.io/  (great editor UI)
- https://www.contentful.com/
- https://www.comfortable.io/
- https://www.takeshape.io/
- https://www.storyblok.com/
- https://www.sanity.io/
- https://kenticocloud.com (great editor UI)
- https://www.datocms.com
- https://www.flatfile.io/ (data import)

#### Opensource

- https://ghost.org/ (great for content publishing)
- https://squidex.io/
- https://www.webiny.com/ and https://github.com/Webiny/webiny-js
- https://strapi.io/
- https://www.netlifycms.org/
- https://getcockpit.com/
- http://prose.io (great for github editing)
- https://directus.io/ (php)
- https://www.getoutline.com/

=> https://headlesscms.org/

##### Resources

- https://medium.com/kata-engineering/headless-wordpress-next-js-what-we-learned-c10abdf80f6a
- https://stackoverflow.com/questions/33713084/download-link-for-google-spreadsheets-csv-export-with-multiple-sheets
- https://blog.usejournal.com/how-to-use-google-sheets-as-a-cms-or-a-database-f9d8e736fdce

## 6. Headless Ecommerce

- https://saleor.io/
- https://snipcart.com/
- https://www.swell.is/
- https://www.medusa-commerce.com
- https://spreecommerce.org

## 7. Automation

Investigate support for webhooks and utomation

- https://ifttt.com/
- https://tray.io/
- https://www.actiondesk.io
- https://automate.io
- https://parabola.io
- https://zapier.com
- https://www.integromat.com/
- https://www.getping.info/
- https://www.useparagon.com/

Also:

- https://stdlib.com/
- https://storyscript.io/
- https://pipedream.com/

Files:

- https://cloudconvert.com/

Request replay:

- https://ralley.io/

## 8. Ajax Navigation

##### Navigation:

- https://github.com/MoOx/pjax [tested ++]
- https://unpoly.com/ [tested --]
- https://swup.js.org/
-  https://github.com/turbolinks/turbolinks [tested --]
- https://sennajs.com/ [tested +]
- https://highway.js.org/ 

###### Related:

- https://stimulusjs.org/
- https://intercoolerjs.org/

##### Reading:

- https://dev.to/jerodsanto/why-we-chose-turbolinks-instead-of-building-an-spa-21o0
- http://uhnomoli.com/2014/01/10/Rolling-your-own-PJAX-implementation-with-History.js/

##### See also: 

- https://github.com/rstacruz/nprogress

## 9. Graph QL

#### Tools

- https://github.com/graphql/graphiql

#### Libraries

- https://github.com/digiaonline/graphql-php
- https://github.com/webonyx/graphql-php

#### Reading

- https://graphql.org/code/#php
- https://github.com/webonyx/graphql-php/tree/master/examples/01-blog
- https://webkul.com/blog/how-to-use-graphql-in-php/

[Previous: Resources](https://github.com/joomlatools/joomlatools-pages/wiki/Resources)

## 10. Cloud Database

- https://www.unbounded.cloud/
- https://fauna.com/
- https://apisentris.com/
- https://www.yugabyte.com/
- https://supabase.io/ (offers db notifications)
- https://baserow.io/
- https://www.dropbase.io/

### Spreadsheets

- https://airtable.com/
- https://seatable.io/

#### Google Sheets

- https://sheety.co 
- https://sheetsu.com
- https://sheetdb.io/
- https://sheetapi.co
- https://community.bearer.sh/pushtogsheet/
- https://steinhq.com/
- https://sheetui.com/
- https://thinkbold.io/

## 11. Javascript libraries

### Sliders

- https://glidejs.com/
- https://splidejs.com/
- https://swiperjs.com/
- http://ganlanyuan.github.io/tiny-slider/

### Image Cropping

- https://github.com/jwagner/smartcrop.js/
- http://jonom.github.io/jquery-focuspoint/
- https://responsifyjs.space/

### Isotope

- https://isotope.metafizzy.co/
- https://www.kunkalabs.com/mixitup/

### Gallery

- https://nanogallery2.nanostudio.org/
- https://sachinchoolur.github.io/lightgallery.js

### Data Table

- https://handsontable.com/
- https://wpdatatables.com/
- https://gridjs.io/
- https://datatables.net/
- https://webix.com/
- https://github.com/admirhodzic/FathGrid

## 12. Image Transformations

### SAAS

- https://imagekit.io/ (free plan)
- https://www.blitline.com/ (free plan)
- https://imgix.com
- https://cloudinary.com/

### Libraries

- https://imgproxy.net/
- https://sharp.pixelplumbing.com/
- https://github.com/libvips/libvips
- https://github.com/h2non/imaginary
- https://github.com/thumbor/thumbor

## 13. Tailwind

- https://tailwindcss.com/doc
- https://awesomeopensource.com/project/aniftyco/awesome-tailwindcss
- https://www.hyperui.dev/

### Generators

- https://tailwind.ink/
- https://javisperez.github.io/tailwindcolorshades/

### Block libraries

- https://flowrift.com
- https://blocks.wickedtemplates.com/
- https://www.tailwind-kit.com/
- https://tailwindcomponents.com/
- https://merakiui.com/
- https://tailwindtemplates.io/
- https://lofiui.co/
- https://tailwind-elements.com/
- https://daisyui.com/
- https://flowbite.com/
- https://alpineapple.dev/