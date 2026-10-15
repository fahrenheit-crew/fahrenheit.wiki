This guide will ensure you are ready to build Fahrenheit mods by building the template mod.

## Preparation

Follow the 'Managed component prerequisites' section of the [build and deployment guide](Build-and-deployment-guide#managed-component-prerequisites).

## Building the template mod

Clone the [template mod](https://github.com/fahrenheit-crew/fh-mods-template), and navigate to the folder you cloned to.

What follows next depends on the tool you chose in the build and deployment guide.
| Build tool    | Instructions |
| ------------  | ------------ |
| CLI .NET SDK  | At a terminal, `dotnet build -c {Debug\|Release} .\Fahrenheit.Mods.Template.slnx`    |
| Visual Studio | Open `Fahrenheit.Mods.Template.slnx`, then `Build > Build Solution` (Ctrl+Shift+B). |

The build should succeed. You will find the result in `artifacts/deploy/{dbg,rel}/mods`.
