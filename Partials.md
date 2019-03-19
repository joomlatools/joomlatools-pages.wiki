## Introduction

Joomlatools Pages allows you to import files relative to the root folder. You can easily configure the root folder in the page:// locator.

The following imports are resolved against the root folder, eg `joomlatools-pages/pages`.

* `file.html`
* `folder/file.html`

The following imports are resolved relative from the folder the template is imported into.

* `../file.html`
* `../folder/file.html`

#### Example:
`<?= import('/templates/file'); ?>`

Will load a partial from root, eg /joomlatools-pages/

`<?= import('../file'); ?>`

## Importing a template from within Joomlatools Pages
Importing templates into other templates is as simple as:

`<?= import('/templates/file'); ?>`

If you want to have multiple templates in your joomlatools-pages/pages folder, you should have an individual folder for each template. 

#### Example:
```
joomlatools-pages/
  - pages/
    - template1/
      - index.php
    - template2/
      - index.php
```
To import the templates, use:
```
<?= import('template1'); ?>
<?= import('template2'); ?>
```
## Importing from a Joomla Template

Joomlatools Pages allows you to import templates from within the active theme.

#### Example:

`<?= import('theme://includes/folder/file'); ?>`

This will include the following file `/root/templates/[active]/includes/folder/file.php` where `[active]` is the active theme in Joomla.