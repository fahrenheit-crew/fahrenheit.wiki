Fahrenheit mods are built on the [Fahrenheit SDK](https://github.com/fahrenheit-crew/fahrenheit/tree/main/src/sdk), which ensures all necessary build properties and dependencies are set.

Depending on your exact needs, you will build your mod against either a global (official) or local (unofficial) SDK.
| SDK type                     | Use case                  |
| ---------------------------- | ------------------------- |
| Global (official)            | Building against a stable, official Fahrenheit. For modders. |
| Local (unofficial)           | Building against a local, modified Fahrenheit. For research/testing/Fahrenheit developers. |

> [!IMPORTANT]
> Publicly distributed mods **must**, without exception, use the global SDK.
>
> Use a local SDK **if, and only if**:
> - you are testing your mod against a pre-release of Fahrenheit.
> - you are preparing changes to Fahrenheit itself. 
>
> Such changes **must** be submitted as a pull request to become an official part of Fahrenheit and included in the next global SDK.
> 
> **Only a mod built against the global, official SDK of a given Fahrenheit version is compatible with it.**

## Global/official SDKs
For each release of Fahrenheit, the corresponding SDK is published as [`Fahrenheit.Sdk`](https://www.nuget.org/packages/Fahrenheit.Sdk) on NuGet.

To build a valid Fahrenheit mod, in your C# project file, you need only specify:
```xml
<Project Sdk="Fahrenheit.Sdk/1.0.0-alpha12">
    <!-- ... -->
</Project>
```
where `1.0.0-alpha12` is replaced by the version of Fahrenheit you wish to build against.

## Local/unofficial SDKs
