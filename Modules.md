A module is a class deriving from [`FhModule`](https://github.com/fahrenheit-crew/fahrenheit/blob/main/src/core/module.cs). They are the basic unit of functionality and organization in Fahrenheit mods.

Mods, unless purely file-based, consist of anywhere from one to an unlimited number of modules. They allow you to split the combined functionality of your mods into smaller, legible, reusable pieces.

Modules may retrieve instances of each other at runtime and invoke each other's functions. They are thus also the point of inter-mod communication.

Beyond being organizational scopes, modules possess the following properties:
- Each gets its own [global and local state](State).
- Each gets its own log file.
- Each gets to specify the games it supports.

### Interacting with modules

For a module to be loaded by the framework, it must be decorated with the [FhLoad](https://github.com/fahrenheit-crew/fahrenheit/blob/6a077ffdf3d9888bad66c74a2740effca4acb36e/src/core/bootloader.cs#L157) attribute. That attribute specifies which games the module supports. If the correct game is launched, exactly one instance of the module will be instantiated.

