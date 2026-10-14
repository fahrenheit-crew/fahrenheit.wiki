Fahrenheit mods are built on the [Fahrenheit SDK](https://github.com/fahrenheit-crew/fahrenheit/tree/main/src/sdk), which ensures all necessary build properties and dependencies are set.

Depending on your exact needs, you will build against either a global (official) or local (unofficial) SDK.
| SDK type                     | Use case                  |
| ---------------------------- | ------------------------- |
| Global (official)            | Building against a stable, official Fahrenheit. For modders. |
| Local (unofficial)           | Building against a local, modified Fahrenheit. For research/Fahrenheit developers. |

> [!IMPORTANT]
> Mods that you intend to distribute **must** use the global SDK. In the overwhelming majority of cases, you should use it.
>
> Use a local SDK **if, and only if,** you are making changes for Fahrenheit itself. Such changes should be submitted as a pull request to become
> an official part of Fahrenheit and included in the next global SDK.

## Global/official SDKs
For each release of Fahrenheit, the corresponding SDK is published as [`Fahrenheit.Sdk`](https://www.nuget.org/packages/Fahrenheit.Sdk) on NuGet.

To build a valid Fahrenheit mod, in your C# project file, you need only specify:
```xml
<Project Sdk="Fahrenheit.Sdk/1.0.0-alpha12">
    <!-- ... -->
</Project>
```
where `1.0.0-alpha12` is replaced by the version of Fahrenheit you actually wish to build against.

A mod built against the official SDK of a given Fahrenheit version is guaranteed to