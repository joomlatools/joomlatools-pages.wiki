Joomlatools Pages is build to be extremely flexible, and it has a close relationship with the Joomla Menu Manager and Menu Items. It does however work a bit different then most Joomla components.

To work Pages requires at least one menu item. The menu item can be defined anywhere in the menu structure, only requirement is the that complete menu item hierarchical path matches your page directory path.

When using pages there are two types of scenario's:

1. You want to use Pages to manage specific pages on your site.
2. You want to use Pages to manage your whole site

### Creating a Page Menu Item

Example, to create a company about page that has the following URL `http://example.com/company/about`, in the menu manager you require following menu item structure: 

```
/
 └──company
    └── about
```

In Pages the directory structure for the about page would look as follows:

```
/pages
 └──company
    └── about.html.php
```

You can also put the page in a subfolder as follows:

```
/pages
 └──company
    └── about
       └── index.html.php
```

The page is now accessible from `http://example.com/company/about

Any pages you now add as children of your about page will also become available, without the need to define additional menu items in Joomla. 

```
/pages
 └──company
    └── about
       └── index.html.php
       └── team.html.php
       └── contact.html.php
```

The team page is now accessible from `http://example.com/company/about/team and the contact page from The page is now accessible from `http://example.com/company/about/contact. 

If you want menu items to be added to your menu structure you still need to create menu items for the team and contact pages in the menu manager. 

### Creating a Site Menu Item

You can also configure Pages as the root menu item of your site. In this case Pages acted as the base component for your site. 

In this scenario you probably don't want to let Joomla render the menu items through a menu module but instead you can create your own navigation in Pages. 