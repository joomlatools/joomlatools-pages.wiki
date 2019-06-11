Joomlatools Pages is build to be extremely flexible, and it has a close relationship with the Joomla Menu Manager and Menu Items. It does however work a bit different then most Joomla components.

To work Pages requires at least one menu item. The menu item can be defined anywhere in the menu structure, only requirement is the that complete menu item hierarchical path matches your page directory path.

When using pages there are two types of scenario's, either you want to use Pages to manage specific pages on your site or you can use Pages to manage your whole site. 

#### Table of Contents
* [Creating a Page Menu Item](#creating-a-page-menu-item)
* [Creating a Site Menu Item](#creating-a-site-menu-item)
* [PathWay Support](#pathway-support)

## Creating a Page Menu Item

To create a company about page with following URL `http://example.com/company/about`, in the menu manager you require following menu item structure: 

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

You can also define the page as a subfolder as follows:

```
/pages
 └──company
    └── about
       └── index.html.php
```

See also: [Page > File Naming](https://github.com/joomlatools/joomlatools-pages/wiki/Page#file-naming)

### Child Pages

Any pages you now add as children of your about page will also become available, without the need to define additional menu items in Joomla. 

```
/pages
 └──company
    └── about
       └── index.html.php
       └── team.html.php
       └── contact.html.php
```

The team page is now accessible from `http://example.com/company/about/team` and the contact page from The page is now accessible from `http://example.com/company/about/contact`. 

If you want menu items to be added to your menu structure you still need to create menu items for the team and contact pages in the menu manager. 

_Note: _Joomlatools Pages has build in support for the [Joomla breadcrumbs module](https://docs.joomla.org/Help39:Extensions_Module_Manager_Breadcrumbs). Any child pages that are not directly linked to will be auto-matically added to the breadcrumbs. 

## Creating a Site Menu Item

You can also configure Pages as the root menu item of your site. In this case Pages acted as the base component for your site. 

In this scenario however Joomla wouldn't be able to create the navigation elements on your site, through it's build in menu modules. Instead you will need to create your navigation yourself in Pages, this is a little bit of extra work but gives you a lot of flexibility! 


