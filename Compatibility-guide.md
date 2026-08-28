This page lists a number of commonly encountered issues when running Fahrenheit standalone, or with other tools.

## Windows systems

Do not run either the game or Fahrenheit as an administrator. This does not work and is strictly unsupported.
- If you see a UAC icon (little shield) over your game executable, right click it, go to `Properties > Compatibility`, 
and ensure `Run this program as an administrator` is **not checked**.

## Linux systems

`PROTON_USE_WINED3D=1` is not supported. Use DXVK instead.

## Other tools

ffgriever's [External File Loader for FFX/FFX-2](https://gitlab.com/ffgriever/ffx-x-2-hd-external-file-loader):
- While the game will start, you may encounter undefined behavior because Fahrenheit has an integrated external file loader.
  - EFL mods are trivially convertible to Fahrenheit format. We recommend that you do so to benefit from load order controls.

[Untitled Project X](https://github.com/Kaldaien/UnX):
- You **must** patch the game executable to be large-address-aware (apply the "4GB patch"), or you will run out of memory on boot.

[RivaTuner Statistics Server](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/):
- You **must** enable 'Use Microsoft Detours API hooking' in `Setup > General > Compatibility properties`.