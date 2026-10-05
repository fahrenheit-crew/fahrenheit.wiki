#### TODO
Manifest format link.
Localization file format link.

A Fahrenheit mod is contained in its own folder, stored under [`mods`](Directory-structure#mods) in the installation directory.

The name of its folder **must** be exactly equal to its manifest ID.

### Mod files

### Mod subfolders

#### `efl`
- Keeps data files which will override the base game. Fahrenheit will load them with its built-in external file loader.
- It can have two subfolders:
  - `x`, for FF X (`FFX_Data.vbf`)
  - `x2`, for FF X-2/X-2 LM (`FFX2_Data.vbf`)
- Each of these folders is taken as the root of their respective VBF. From them, you mirror the folder and file paths of the VBF.
- For example, to replace `ffx_ps2\ffx\master\jppc\battle\kernel\takara.bin`, place it in `efl\x\ffx_ps2\ffx\master\jppc\battle\kernel\takara.bin`.

#### `lang`
- Keeps localization data for your mod, to be used with Fahrenheit's localization API.
- It contains **one folder per module**, named after the module's full type name. Each then contains one or more localization data files.
- A localization data file must be named exactly `{LANG_ID}.json`, where `{LANG_ID}` is a ISO 639 language ID. 
- For the list of recognized language IDs, see [`src/core/i18n_cctor.cs`](https://github.com/fahrenheit-crew/fahrenheit/blob/main/src/core/i18n_cctor.cs).
- {LINK LOCALIZATION FILE FORMAT TBD}

#### `resources`
- This folder is provided for the mod to use as it deems fit. Its contents are not prescribed in any way or form.

