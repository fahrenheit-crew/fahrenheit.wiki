This page lists a number of commonly encountered issues when running Fahrenheit standalone, or with other tools.

## General notes

Fahrenheit only works with **genuine, original Steam copies** of the [Final Fantasy X/X-2 HD Remaster](https://store.steampowered.com/app/359870/).

We offer **no support**, and provide **no guarantee of functionality** for any other variants of this game.

> [!NOTE]
> Fahrenheit does not check the game's version or provenance. However, it relies on the game binary's _exact_ layout.
>
> Thus, any modified binaries will naturally cause errors that we cannot and will not fix.

## Windows systems

Do not run either the game or Fahrenheit as an administrator. This does not work and is **strictly unsupported**.

If you see a UAC icon (little blue shield) over your game executable:
- Right click it and go to `Properties > Compatibility`.
- Ensure `Run this program as an administrator` is **not checked**.

## Linux systems

`PROTON_USE_WINED3D=1` is not supported. Use DXVK instead.

## Other tools

### ffgriever's [External File Loader for FFX/FFX-2](https://gitlab.com/ffgriever/ffx-x-2-hd-external-file-loader):
- You may encounter undefined behavior because Fahrenheit has an integrated external file loader.

EFL mods are trivially convertible to Fahrenheit format. We strongly recommend that you do so and use the integrated EFL.

### [Untitled Project X](https://github.com/Kaldaien/UnX):
- You **must** patch the game executable to be large-address-aware (apply the "4GB patch").

If you do not, the game will run out of memory and crash on boot.
- We strongly recommend that you use mainline [Special K](https://github.com/SpecialKO/SpecialK) instead. 
- UnX has no functionality that cannot be replicated with a Fahrenheit mod.

### [Special K](https://github.com/SpecialKO/SpecialK):
- You **must** patch the game executable to be large-address-aware (apply the "4GB patch").

If you do not, the game will run out of memory and crash on boot.
- `v1.0.0-alpha12` and later: You **must** pass `--external-debugger` in the SK(IF) launch options when launching Fahrenheit.

If you do not, the game will deadlock on boot because both SK and Fahrenheit attempt to act as symbol and crash handlers.

### [RivaTuner Statistics Server](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/):
- You **must** enable 'Use Microsoft Detours API hooking' in `Setup > General > Compatibility properties`.

If you do not, Fahrenheit's user interface will not display, making you unable to save/load and interact with mods.