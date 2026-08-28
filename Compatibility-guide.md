This page lists a number of commonly encountered issues when running Fahrenheit standalone, or in conjunction with other tools.

- Do not run either the game or Fahrenheit as an administrator. This does not work and is strictly unsupported. 
If you see a UAC icon (little shield) over your game executable, right click it, go to `Properties > Compatibility`, 
and ensure `Run this program as an administrator` is **not checked**.

- Fahrenheit comes with an integrated external file loader. If you simultaneously use ffgriever's
[External File Loader for FFX/FFX-2](https://gitlab.com/ffgriever/ffx-x-2-hd-external-file-loader), the resulting behavior is undefined.

- If you use [Untitled Project X](https://github.com/Kaldaien/UnX) with Fahrenheit,
you **must** patch the game executable to be large-address-aware (apply the "4GB patch"). If you don't, you will run out of memory at boot.

- If you use [RivaTuner Statistics Server](https://www.guru3d.com/download/rtss-rivatuner-statistics-server-download/) with Fahrenheit,
you **must** enable 'Use Microsoft Detours API hooking' in `Setup > General > Compatibility properties`.