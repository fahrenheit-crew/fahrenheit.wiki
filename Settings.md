Settings are configurable, persistent, strongly typed values a mod can refer to for configuration.

## Declaration and usage
Settings derive from [`FhSetting<T>`](https://github.com/fahrenheit-crew/fahrenheit/blob/ee0d0f9dc3d8e4ca7315cec3ebc834445721ee05/src/core/settings.cs#L240), where `T` is the type of value they contain.

Fahrenheit offers several basic derivations out of the box.
| Type name                    | Primitive type            |
| ---------------------------- | ------------------------- |
| FhSettingText                | `string`                  |
| FhSettingToggle              | `bool`                    |
| FhSettingNumber<T>           | Any [`INumber<T>`](https://learn.microsoft.com/en-us/dotnet/api/system.numerics.inumber-1?view=net-10.0) |

To use settings, create a class inheriting [`FhSettingProvider<T>`](https://github.com/fahrenheit-crew/fahrenheit/blob/ee0d0f9dc3d8e4ca7315cec3ebc834445721ee05/src/core/settings.cs#L29), where `T` is the type of your module. See [Modules](Modules).     

## The mod configuration UI

