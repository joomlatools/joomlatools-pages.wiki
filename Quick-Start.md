This is a step-by-step walkthrough on installing and building your first page with Joomlatools Pages. 

### Create the root folder

In the root folder of your Joomla installation, create the following folder structure:

- joomlatools-pages
   - pages
   - cache

### Setup filesystem permissions

Pages has a build in transparent self re-validating cache. The `/joomlatools-pages/` cache directory will be used by Pages to store cache and **needs to be writable by PHP**. 

### Create your first page 

To create a new page, simply go to your `/joomlatools-pages/pages` directory and add a new file. In this example, we'll use the file `hello.html` but you can name it anything you like. Open the file in a text editor and paste the following snippet:
```
<h3>Hello World!</h3>
<p>Welcome to my new page.</p>
```

Now save this, and in your browser go to http://example.com/index.php/hello 

If you have url rewriting enabled (recommended) in Joomla you can drop the /index.php and use http://example.com/hello 

### Creating a menu item (optional)

The following steps are options and not required, however if you want Joomla to show a menu item for your page you can do so by creating one. 

In the administrator interface, go to your menu manager and create a new menu item. The Menu Item Type should be **Pages > Default**. Add the title and alias, making sure that the alias matches the file you created.
For example:
* Title: `Hello World`
* Alias: `hello`

##

[Previous: Installation](https://github.com/joomlatools/joomlatools-pages/wiki/Installation) | [Next: Principles](https://github.com/joomlatools/joomlatools-pages/wiki/Principles)