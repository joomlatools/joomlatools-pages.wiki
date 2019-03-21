### Installing with Composer
At the root of your Joomla site, edit `composer.json` and add the following:
```
"minumum-stability": "dev"
```

In your terminal, go to your Joomla site folder and run the following command:
```bash
$ composer require joomlatools/pages:v0.7.0 --ignore-platform-reqs
```

### Installation for development within [Joomlatools Vagrant Box](https://github.com/joomlatools/joomlatools-vagrant)

1. In your Joomlatools Box, create your site.
```
$ joomla site:create mysite
```

2. Clone or download [Joomlatools Framework](https://github.com/joomlatools/joomlatools-framework) and [Joomlatools Pages](https://github.com/joomlatools/joomlatools-pages) into your Projects folder.

3. Symlink `joomlatools-framework` and `joomlatools-pages` into your site.
```
$ joomla extension:symlink mysite joomlatools-framework
$ joomla extension:symlink mysite joomlatools-pages
```
4. Register the framework and the pages component:
```
$ joomla extension:register mysite joomlatools plugin
$ joomla extension:register mysite pages component
```
5. In your terminal, go to your `joomlatools-framework` directory and run the following:
```
$ git checkout develop
```
6. In the root folder of your Joomla installation, create the following folder structure:
    * joomlatools-pages
        * pages

7. Login to your site administrator with the login details `admin`/`admin`. Navigate to **Extensions > Manage** and you should find **joomlatools** and **pages** in the list.

Congratulations! You are all set to create your first page.