Joomlatools Pages has build in support for Joomla Modules, with Pages modules no longer need to instantiate and managed through the [Joomla Module Manager](https://docs.joomla.org/Help39:Extensions_Module_Manager).

Pages can create module positions, allows to dynamically inject content into any module position and can instantiate installed modules on the fly, passing in module parameters.

#### Table of Contents
* [Injecting in a module position](#injecting-in-a-module-position)
* [Defining module positions ](#defining-module-positions)

## Injecting in a module position

You can either create a "virtual" module and inject the content into the position you specify, or you can define a module name (which needs to exist in Joomla) and instantiate the module.

### Creating a module

To create a module use the following syntax:

````html
<ktml:module position="[position]">
   [content]
</ktml:module>
````

where `[position]` is the name of the position and `[content]` is the content to be inserted.

### Instantiating a module

To instantiate an installed Joomla module use the following syntax:

````html
<ktml:module position="[position]" name="[module]">
````

where `[position]` is the name of the position and `[name]` is the module name to be created.

### Module Attributes

#### Prepend

By default modules are prepended to to the modules in the module position, to append a module add the `prepend` attribute and set it to FALSE. For example:

````html
<ktml:module position="[position]" name="[module]" prepend="false">
````

#### Style

The [module chrome](https://docs.joomla.org/Module_chrome) can be defined through the style attribute. 

````html
<ktml:module position="[position]" name="[module]" style="[style]"> 
````

Style can be a comma separate list of different chromes, the module will be wrapped in FIFO order, meaning that the first defined style becomes the inner wrapper, and the last defined style the outer wrapper. 

_Note:_ If the modules position has it's own style defined the module style will override this for this specific module.

#### Custom

Custom module parameters can be defined as attributes, for example:

````html
<ktml:module position="sidebar" name="menu" title="Side Menu" class="sidemenu" startlevel="1" endlevel="3">
````

## Defining module positions 

To define a module position use the following syntax:

```html
<html:modules position="[position]" condition="[condition]">
```

where `[position]` is the name of the position and `[condition]` is an optional condition. Only if the condition evaluates to TRUE the modules will be rendered. 

### Using conditions

A condition uses position names and supports following logic operators: `+ | - | * | / | == | != | <> | < | > | <= | >= | and | or | xor`. 

For example

```html
<html:modules position="sidebar" condition="sidebar >=2 and menu != 0">
```

### Wrapping modules

If you want to wrap the modules inside a html element to apply additional styling you can for example do the following: 

```html
<khtml:modules position="sidebar" condition="sidebar >= 2">
<div class="modules">   
   <ktml:modules:content>
</div>
</ktml:modules>
```

The `<ktml:modules:content>`element will be replaced with the modules, and it allows you to wrap the modules with additional html that only be rendered if the sidebar contains at least two modules.

### Modules Attributes

#### Style

The [module chrome](https://docs.joomla.org/Module_chrome) can be defined through the style attribute. 

````html
<ktml:modules position="[position]" style="[style]"> 
````

Style can be a comma separate list of different chromes, the module will be wrapped in FIFO order, meaning that the first defined style becomes the inner wrapper, and the last defined style the outer wrapper. 

_Note:_ If an individual module in the position has it's own style defined the modules style will not be applied. 