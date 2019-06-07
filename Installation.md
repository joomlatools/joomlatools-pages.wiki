Joomlatools Pages can be installed in two ways, using Composer or using our Joomlatools Console.  

#### Table of contents
- [Requirements](#requirements)
- [Installing with Composer](#installing-with-composer) (for testing)
- [Installing with Console ](#installing-with-console)  (for development)

## Requirements

* Joomla 3.6.5 
* PHP7 or newer

## Installing with Composer

This is the default and recommended installation procedure and is intended if you want to start exploring pages for your own Joomla sites. 

1. Install [Joomlatools Vagrant Box](https://github.com/joomlatools/joomlatools-vagrant)

3. In your Joomlatools Box, create your site.
```
$ joomla site:create mysite
```

3. At the root of your Joomla site, edit `composer.json` and add the following:
```
"minimum-stability": "dev"
```

3. In your terminal, go to your Joomla site folder and run the following command:
```bash
$ composer require joomlatools/pages:v0.10.0 --ignore-platform-reqs
```
4. Login to your site administrator with the login details `admin`/`admin`. 
5. Navigate to **Extensions > Manage** and you should find **joomlatools** and **pages** in the list.

## Installation with Console 

This installation procedure is intended for if you want to contribute to Pages development. It sets up Pages directly from Git to allow you to easily submit PR's. 

1. Install [Joomlatools Vagrant Box](https://github.com/joomlatools/joomlatools-vagrant)

2. In your Joomlatools Box, create your site.
```
$ joomla site:create mysite
```

3. Clone or download [Joomlatools Framework](https://github.com/joomlatools/joomlatools-framework) and [Joomlatools Pages](https://github.com/joomlatools/joomlatools-pages) into your Projects folder.

4. Symlink `joomlatools-framework` and `joomlatools-pages` into your site.
```
$ joomla extension:symlink mysite joomlatools-framework
$ joomla extension:symlink mysite joomlatools-pages
```
5. Register the framework and the pages component:
```
$ joomla extension:register mysite joomlatools plugin
$ joomla extension:register mysite pages component
```
6. Login to your site administrator with the login details `admin`/`admin`. 
7. Navigate to **Extensions > Manage** and you should find **joomlatools** and **pages** in the list.

Congratulations! You are all set to create your first page.


## Installation

Go to the root directory of your Joomla installation in the command line and execute this command:

```
composer require joomlatools/pages --ignore-platform-reqs
```

Note: You need to use the `--ignore-platform-reqs` flag if not the installation will fail due to a mismatch in the platform constraint. Joomla requires PHP 5.3.10 as a minimum while Joomlatools Pages is set to minimum PHP7