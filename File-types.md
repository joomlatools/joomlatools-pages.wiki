Joomlatools Pages templates can be of different filetypes. As of now, you can use three (3) types of files as page templates:
  * .html
  * .php
  * .md

Although HTML and PHP files are supported out of the box, Markdown files require an external package in order for it to work. To enable support for Markdown files, run the following commands in the root of your Joomla installation:
```
sudo apt-get install php7.1-ldap
composer require michelf/php-markdown
```