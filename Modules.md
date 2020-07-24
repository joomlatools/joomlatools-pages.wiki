Joomlatools Pages has built-in support for Joomla Modules. With Pages, modules no longer need to be instantiated and managed through the [Joomla Module Manager](https://docs.joomla.org/Help39:Extensions_Module_Manager).

Pages can create custom module positions, allowing you to dynamically inject content into any module position and can instantiate installed modules on the fly, passing in module parameters.

#### Table of Contents
* [Injecting in a module position](#injecting-in-a-module-position)
   * [Creating a virtual module](#creating-a-virtual-module)
   * [Instantiating a Joomla module](#instantiating-a-joomla-module)
   * [Module parameters](#module-parameters)
* [Defining module positions](#defining-module-positions)
   * [Using conditions](#using-conditions)
   * [Wrapping modules](#wrapping-modules)
   * [Position parameters](#position-parameters)

## Injecting in a module position

You can either create a "virtual" module and inject the content into the position you specify, or you can define a module name (which needs to exist in Joomla) and instantiate the module. The position to inject in can either be a position defined by your template or a [custom position](#defining-module-positions).

### Creating a virtual module

To create a module use the following syntax:

````html
<ktml:module position="[position]">
   [content]
</ktml:module>
````

where `[position]` is the name of the position and `[content]` is the content to be inserted.

### Instantiating a Joomla module

To instantiate an installed Joomla module use the following syntax:

````html
<ktml:module position="[position]" name="[module]">
````

where `[position]` is the name of the position and `[name]` is the module name to be created. 

### Specifying Parameters

The `<ktml:module>` syntax allows you to define additional module attributes as xml-style attributes.

#### Title

The module title can be defined using the `title` attribute

For example:

````html
<ktml:module position="[position]" name="[module]" title="[My Module Tile]">
````

#### Prepend

By default modules are prepended to the modules in the specified module position, to append a module instead add the `prepend` attribute and set it to FALSE. For example:

````html
<ktml:module position="[position]" name="[module]" prepend="false">
````

#### Style

The [module chrome](https://docs.joomla.org/Module_chrome) can be defined through the `style` attribute. 

````html
<ktml:module position="[position]" name="[module]" style="[style]"> 
````

Style can be a comma-separated list of different chromes, the module will be wrapped in FIFO order, meaning that the first defined style becomes the inner wrapper, and the last defined style the outer wrapper. 

_Note:_ If the modules position has its own style defined the module style will override this for this specific module.

#### Params

Module parameters can be defined by passing a json string to the `params` attribute, for example:

````html
<ktml:module position="sidebar" name="menu" title="Side Menu" params="<?= json(['startlevel' => 1, 'endlevel' => 3, 'menutype' => 'mainmenu'], true); ?>">
````

## Defining module positions 

To define a module position use the following syntax:

```html
<ktml:modules position="[position]" condition="[condition]">
```

where `[position]` is the name of the position and `[condition]` is an optional condition. Only if the condition evaluates to TRUE the modules will be rendered. 

### Using conditions

A condition uses position names and supports following logic operators: `+ | - | * | / | == | != | <> | < | > | <= | >= | and | or | xor`. 

For example

```html
<html:modules position="sidebar" condition="sidebar >=2 and menubar != 0">
```

Will only render the sidebar modules if there are at least 2 modules injected in the position and the menu position is not empty.

### Wrapping modules

If you want to wrap the modules inside a HTML element to apply additional styling you can for example do the following: 

```html
<khtml:modules position="sidebar" condition="sidebar >= 2">
<div class="modules">   
   <ktml:modules:content>
</div>
</ktml:modules>
```

The `<ktml:modules:content>` element will be replaced with the modules and it allows you to wrap the modules with additional HTML, that will only be rendered if the sidebar contains at least two modules.

### Position parameters

The `<ktml:module>` syntax allows you to define additional position parameters as xml-style attributes. 

#### Style

The [module chrome](https://docs.joomla.org/Module_chrome) can be defined through the style attribute. 

````html
<ktml:modules position="[position]" style="[style]"> 
````

Style can be a comma-separated list of different chromes, the module will be wrapped in FIFO order, meaning that the first defined style becomes the inner wrapper, and the last defined style the outer wrapper. 

_Note:_ If an individual module in the position has its own style defined the modules style will not be applied. 

#### Custom

Custom module position attributes are passed to the [`onRenderModule` and `onAfterRenderModule` events](https://docs.joomla.org/Plugin/Events/Module) and can be used by plugins. For more information please refer to the plugin documentation of the specific module plugin for more information on what parameters they support.

##

[Previous: Helpers](https://github.com/joomlatools/joomlatools-pages/wiki/Helpers) | [Next: Collection](https://github.com/joomlatools/joomlatools-pages/wiki/Collection)