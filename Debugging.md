Joomlatools Pages has a built-in debugger to help you understand errors and exceptions. To enable it, set the **Debug Joomla** configuration to **Yes**, and **Error Reporting** to **development** in Joomla's global configuration.

![](https://www.joomlatools.com/images/developer/framework/x-joomlatools-framework-debugger.png.pagespeed.ic.HXtlnSnnI8.png)

## Using Xdebug

If you have Xdebug enabled the framework will automatically enable the debugger. You can enable Xdebug in a [single command](https://www.joomlatools.com/developer/tools/vagrant/commands/xdebug/) if you are using our [Vagrant Box](https://www.joomlatools.com/developer/tools/vagrant/).

_Note:_ With XDebug enabled the built-in debugger will be able to show a complete stacktrace for any type of error, including fatal errors. Without it enabled fatal errors will only show the location they have been thrown in. 

## Using IDEs

We have also written specific tutorials on how to debug with our favourite IDEs, as used by our team:

- PHPStorm: Using PhpStorm as IDE? Check our blog post on [Debugging Joomla with PhpStorm & Xdebug](https://www.joomlatools.com/blog/developer/debugging-joomla-with-phpstorm/).
- SublimeText: [Debugging Joomla with SublimeText and Xdebug](https://www.joomlatools.com/blog/developer/debugging-joomla-with-sublimetext-and-xdebug)

##

[Previous: Multisite](https://github.com/joomlatools/joomlatools-pages/wiki/Multisite) | [Next: Cookbook](https://github.com/joomlatools/joomlatools-pages/wiki/Cookbook)