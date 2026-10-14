A module is a class deriving from [`FhModule`](https://github.com/fahrenheit-crew/fahrenheit/blob/main/src/core/module.cs). They are the basic unit of functionality and organization in Fahrenheit mods. 

Mods (unless purely file-based) consist of anywhere from one to an unlimited number of modules. They allow you to split the combined functionality of your mods into smaller, legible, reusable pieces.

Beyond being organizational scopes, modules possess the following properties:
- Each gets its own [global and local state](State).
- Each gets its own log file.