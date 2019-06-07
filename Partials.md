Partials are generally small and reusable chunks of code. You can build sections of a page and reuse them on different pages without the need to repeat yourself. In other words, partials help you keep your templates clean and [DRY](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself).

By default, you can import partials relative to the root pages folder (`joomlatools-pages/pages`). If you want to change this, you can easily configure the root folder in the `page://` locator.

The path to resolve the location of the partial can be both relative to the folder the partial is imported in, or absolute to the root pages folder.

The following partials are resolved against the root pages folder:

* `file.html`
* `folder/file.html`

The following partials are resolved relative to the folder the partials is imported into.

* `../file.html`
* `../folder/file.html`

## Importing a partial 
Importing partials into other partials is as simple as:

`<?= import('/partials/file'); ?>`

If you want to have multiple partials in your `joomlatools-pages/pages` folder, you should have an individual folder for each partial. 

#### Example:
```
joomlatools-pages/
  - pages/
    - partial1/
      - index.php
    - partial2/
      - index.php
```

To import the partials, use:
```
<?= import('partial1'); ?>
<?= import('partial2'); ?>
```
## Importing a partial from a Joomla Template

Joomlatools Pages allows you to import a partial from within the active Joomla theme. This can be done by using `theme://` which is equivalent to the actual path of your active Joomla template.

#### Example:

```
<?= import('theme://includes/folder/file'); ?>
```

is equivalent to:
```
<?= import('/root/templates/[active]/includes/folder/file'); ?>
```

This will include the following file `/root/templates/[active]/includes/folder/file.php` where `[active]` is the active theme in Joomla.

