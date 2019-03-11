By default, Pages sorts your files and folders alphabetically. But if you want to set a custom order for your files and folders, all you need is a `.order.[format]` file. Inside this file, you can specify the order of all the data files of a folder.

### Example
Let's say you have pages `home.html.php`, `about.html.md`, and `contact.html.md`. Without the `.order` file, the pages will be ordered alphabetically as:
```
* about.html.md
* contact.html.md
* home.html.php
``` 

But if we want the home page to go first, we could create a file called `.order.yaml` which contains the following:
```
- home.html.php
- about.html.md
- contact.html.md
```

## Notes
* The file types you can use for the order file are **YAML**, **JSON**, **INI**, **PHP**, and **XML**.
* The page ordering is also not limited to files. You can order both files and folders.

### Example:
```
- fileA.html.md
- fileB.html.md
- folder1
- folder2
```