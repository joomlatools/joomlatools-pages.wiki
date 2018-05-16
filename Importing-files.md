Joomlatools Pages allows you to import files relative to the root folder. You can easily configure the root folder in the page:// locator.

Following imports are resolved against the root folder, eg `joomlatools-pages/pages`.

* `file.html`
* `folder/file.html`

Following imports are resolved relative from the folder the template is imported into.

* `../file.html`
* `../folder/file.html`

#### Example:
`<?= import('/templates/file'); ?>`

Will load a partial from root, eg /joomlatools-pages/

`<?= import('../file'); ?>`

Will load a partial relative from the file the import is used into

### Import a Joomla template
Joomlatools Pages allows you to import templates from your active theme using theme://.

#### Example:

`<?= import('theme/includes/file'); ?>`

Will include the following file `/root/templates/[active]/includes/file`, where `[active]` is the active template in Joomla.